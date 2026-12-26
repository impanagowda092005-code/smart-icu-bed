# VitalWatch ICU: patient monitoring and early warning

A multi-page web application (HTML, CSS and JavaScript only) for continuous ICU vital-sign monitoring, condition-risk screening, alerting with SMS, historical graphs and reports. White and red interface, dummy data included, optional online database (Firebase Cloud Firestore).

> Decision support only. Risk-model weights are demonstration values and are not clinically validated. The system does not replace clinical judgment or validated medical procedures.

## Run it

1. Unzip the folder.
2. Serve it from a local web server (recommended), for example:
   - VS Code: install **Live Server**, right-click `index.html`, choose *Open with Live Server*
   - or `python -m http.server 8000` in the folder, then open http://localhost:8000
3. Sign in with a demo account:

| Username | Password | Role | Can access |
|---|---|---|---|
| `admin` | `Admin@123` | Administrator | Everything |
| `drrao` | `Doctor@123` | Doctor | Overview, patient monitor, alerts, reports, patients, datasets |
| `priya` | `Nurse@123` | Nurse (N-01, beds 01–02) | Overview, patient monitor, alerts, reports |
| `kavya` | `Nurse@123` | Nurse (N-02, beds 03–04) | Same as above |

An internet connection is needed for Google Fonts, Chart.js (graphs) and Firebase.

## Pages

| File | Feature |
|---|---|
| `index.html` | Sign in, demo accounts |
| `dashboard.html` | Live bed grid: ECG trace, HR, SpO₂, BP, temperature, RR, NEWS2, four condition-risk meters, open-alert feed with acknowledge |
| `patient.html?id=P-1001` | Full bedside monitor, condition-risk breakdown with reasons, abnormal readings and trends, graphs (30 min to all), manual reading entry, physical sensor connection, readings table and CSV export |
| `alerts.html` | Alert register with filters, acknowledge with notes, response times, SMS log, CSV export |
| `patients.html` | Bed map, admit, edit, assign nurse, discharge, readmit |
| `nurses.html` | Nurse contacts for SMS, test SMS, login accounts and roles |
| `datasets.html` | Five sample datasets, CSV upload, manual entry, preview, offline analysis, replay into a bed, import to history |
| `reports.html` | Patient monitoring report or unit summary, print or save as PDF, CSV |
| `settings.html` | Screening thresholds, trend limits, analysis method, alert rules, SMS gateway, simulation, online database |

## How the analysis works (`assets/js/engine.js`)

Every new reading (simulation, sensor, manual or dataset replay) goes through `ICU.ingest()`:

1. **Vital thresholds**: each vital is normal, moderate or critical using the limits in Settings.
2. **NEWS2** aggregate score (consciousness and supplemental oxygen not captured; assumed alert and room air).
3. **Trend analysis**: least-squares slope over the last 30 minutes for HR, SpO₂, systolic BP, RR and temperature.
4. **Four condition screens**, each combining a rule level and a logistic risk model (the higher level wins in "rules with model" mode):
   - **Sepsis risk**: SIRS vital-sign criteria, qSOFA (RR ≥ 22, SBP ≤ 100), fever or hypothermia, MAP, HR trend
   - **Cardiac deterioration**: ECG rhythm (AF, PVCs, ST elevation, VT), tachy/bradycardia, MAP, HR and BP trends
   - **Respiratory deterioration**: RR, SpO₂, RR and SpO₂ trends
   - **Hypoxemia**: SpO₂ bands (< 94, < 92, < 88), sustained low SpO₂ over 10 minutes, falling trend
5. **Alerts** are raised for high or critical condition risk, any critical vital sign, and optionally concerning trends. Each alert records patient ID, bed, type, severity, timestamp, assigned nurse, SMS status and acknowledgement (who, when, response time, note). Repeat alerts are suppressed for the cooldown period; a rise in severity raises a new escalated alert.

To plug in a model trained on real data (for example on MIMIC-IV or eICU), replace the `z = …` lines in `sepsis()`, `cardiac()` and `respiratory()` with your model's coefficients, or call an inference API from `ICU.ingest()`.

## Online database (Firebase Cloud Firestore)

1. Create a project at https://console.firebase.google.com and add a **Web app**.
2. Create a **Cloud Firestore** database.
3. Either paste the `firebaseConfig` object into `assets/js/config.js`, or sign in as `admin`, open **Settings → Online database**, paste it and select **Connect**.
4. Select **Upload data from this browser** once to copy the sample patients, nurses and accounts.

Collections used: `patients`, `nurses`, `users`, `datasets`, `readings` (manual, sensor and dataset readings), `alerts`, `settings`. Simulated readings stay in each browser to keep database usage low. Alerts sync live between devices, so an acknowledgement on one screen shows on the others.

Starter security rules for **testing only**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.time < timestamp.date(2027, 1, 31);
    }
  }
}
```

Before any real patient data: add Firebase Authentication, restrict rules to `request.auth != null` (and per-role claims), and follow your hospital's data-protection requirements. The built-in login uses SHA-256 password hashes and session storage, which is fine for demonstrations but not for production.

## SMS notifications

By default SMS is **simulated**: every message is composed and logged in the SMS log with status `simulated`. To send real messages, deploy a small server function that holds your gateway keys, then in **Settings → SMS notifications** choose *Send through an SMS gateway endpoint* and paste its URL.

The app sends: `POST {url}` with JSON `{"to": "+919845011223", "message": "ICU ALERT [CRITICAL] Bed ICU-02 …", "alertId": "…", "severity": "…", "bed": "…", "patientId": "…"}` and an optional `Authorization: Bearer <token>` header.

Example Firebase Cloud Function using Twilio (needs the Blaze plan):

```js
// functions/index.js
const { onRequest } = require('firebase-functions/v2/https');
const twilio = require('twilio');

exports.sendSms = onRequest(
  { cors: true, secrets: ['TWILIO_SID', 'TWILIO_TOKEN', 'TWILIO_FROM', 'SMS_BEARER'] },
  async (req, res) => {
    if (req.method !== 'POST') return res.status(405).send('POST only');
    if (req.get('Authorization') !== 'Bearer ' + process.env.SMS_BEARER) return res.status(401).send('Unauthorized');
    const { to, message } = req.body || {};
    if (!to || !message) return res.status(400).send('to and message are required');
    const client = twilio(process.env.TWILIO_SID, process.env.TWILIO_TOKEN);
    const sms = await client.messages.create({ to, from: process.env.TWILIO_FROM, body: message });
    res.json({ sid: sms.sid });
  }
);
```

For Indian numbers you can swap Twilio for an Indian gateway such as Fast2SMS or MSG91 inside the same function; DLT template registration is required for transactional SMS in India.

## Physical sensors

On a patient monitor page select **Sensor**, then either connect a USB serial device (Chrome or Edge desktop, 115200 baud) or a WebSocket stream (for example an ESP32). Send one line per reading:

```
{"hr":82,"spo2":97,"sbp":120,"dbp":78,"temp":36.9,"rr":16,"rhythm":"Normal sinus rhythm"}
HR:82,SPO2:97,SBP:120,DBP:78,TEMP:36.9,RR:16
```

Partial lines are fine (for example only `HR` and `SPO2` from a MAX30102); other vitals carry forward. Simulation stops for that bed while the sensor is connected.

## Dataset CSV format

```
timestamp,heart_rate,spo2,systolic,diastolic,temperature,resp_rate,ecg_rhythm
2026-11-02T10:00:00Z,84,97,122,78,37.1,16,Normal sinus rhythm
```

Common alternative headings (`HR`, `SpO2`, `SBP`, `BP` as `120/80`, `Temp`, `RR`) are recognised. `timestamp` and `ecg_rhythm` are optional. Download the template from the Datasets page.

## Project structure

```
index.html  dashboard.html  patient.html  alerts.html  patients.html
nurses.html datasets.html   reports.html  settings.html
assets/css/style.css
assets/js/config.js      Firebase config (optional)
assets/js/store.js       Local cache and Firestore sync
assets/js/seed.js        Dummy patients, nurses, accounts, sample datasets, scenarios
assets/js/engine.js      Screening rules, risk models, trends, alerts, SMS, ingest
assets/js/simulator.js   Live simulation, dataset replay, sensor input
assets/js/ecg.js         ECG waveform renderer
assets/js/charts.js      Chart.js helpers
assets/js/layout.js      Login, role access, navigation, shared UI
assets/js/pages/*.js     One script per page
```

Only one browser tab runs the simulator at a time; other tabs follow along through shared storage.
