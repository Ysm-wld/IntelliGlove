![IntelliGlove: the first glove prototype beside the mobile app in demo mode](docs/images/overview.jpg)

# IntelliGlove

A sensor glove for reading Arabic Sign Language letters, and the backend, mobile app and dashboard built around it.

Digital tools for Arabic Sign Language are scarce, and most existing work depends on a camera. IntelliGlove puts the sensors on the hand instead, so lighting, background and privacy stop being the problem. Five flex sensors measure finger bend, an inertial sensor measures hand orientation and motion, and a classifier trained on the team's own recordings maps each gesture to one of 28 letters.

**Contents:** [Status](#status) · [Hardware](#hardware) · [Dataset and model](#dataset-and-model) · [Results](#results) · [Software platform](#software-platform) · [Run it](#run-it) · [Limits](#limits) · [Team](#team)

## Status

The software platform runs. The full path from a moving hand to a letter on the phone is not connected yet.

![What exists and what is still missing in the IntelliGlove system](docs/images/system-status.png)

| Part | State |
|---|---|
| First glove prototype | Built; used over USB serial |
| Flutter app, FastAPI backend, React dashboard, PostgreSQL schema | In this repository, with tests |
| Model registry and inference service | In this repository |
| Trained classifier and training code | Built for the thesis, not in this repository |
| Dataset | Collected, not released yet |
| Glove-to-backend link | Not implemented; the admin Seed Tool simulates it |
| Feature step in the inference service | Not implemented |

**Why the feature step matters.** The thesis classifier reads 559 features computed over a 251-step recording. The service here passes 11 raw values from a single moment to the model. The two need a windowing and feature-extraction stage between them before the trained classifier can be used.

## Hardware

![Prototype 1 wiring: five flex sensors on GPIO 4 to 8, MPU-6050 over I2C, USB to a host computer](docs/images/prototype-wiring.png)

The photo at the top is the first prototype, on an ESP32-WROVER-E development board. A smaller second version around the Waveshare ESP32-S3-Touch-LCD-1.28 is designed, with an integrated display and battery management; the thesis lists its pin assignments as provisional. Firmware is not in this repository.

## Dataset and model

| | |
|---|---|
| Recordings | 2,910 across 28 letters, 101 to 117 per letter |
| Participants | Seven; not everyone recorded every letter |
| Recording | 5 seconds at 50 Hz, 251 time steps |
| Channels | 13: five flex, three accelerometer, three gyroscope, and the magnitude of each inertial signal |
| Features | 43 descriptors per channel, 559 in total |
| Classifier | Extra Trees, 200 trees, chosen from seven candidates by five-fold cross-validation |

The descriptors cover level, spread, shape, energy, change over time and autocorrelation. Autocorrelation, derivative and distribution features ranked highest, which suggests the movement within a gesture carries information that a single frame would miss.

## Results

| Test | Result |
|---|---|
| Fixed 80/20 split | 98.28% accuracy |
| 30 repeated splits | 97.98% ± 0.53 |
| Balanced accuracy, macro F1 | 97.98%, 97.97% |

**Read these as same-signer results.** Recordings from one person can appear in both training and test data. Participant IDs were not kept with the samples, so accuracy on a new signer is unknown.

Simulated sensor features derived from public image datasets gave 77.57% on an Arabic set and 91.15% on an English set. After calibration on target data, the Arabic result rose to 90.48%. The [thesis](IntelliGlove_Thesis.pdf) has the full method and the comparison with a published glove dataset.

## Software platform

| Translate | Pair a device | Practice | Analytics |
|:---:|:---:|:---:|:---:|
| <img src="assets/translation.jpeg" width="190" alt="Translation screen showing an Arabic letter, in demo mode"> | <img src="assets/pairing.jpeg" width="190" alt="Device pairing screen with a demo glove"> | <img src="assets/practice.jpeg" width="190" alt="Practice mode for learning signs"> | <img src="assets/analytics.jpeg" width="190" alt="Weekly gesture analytics"> |

<sub>Screens use demo data and a simulated glove. The app also has <a href="assets/home.jpeg">home</a>, <a href="assets/smart_home.jpeg">smart home</a>, <a href="assets/sos.jpeg">SOS</a> and <a href="assets/health.jpeg">health</a> screens.</sub>

<img src="assets/admin_dashboard.png" width="100%" alt="React administration dashboard overview">

- **Backend:** FastAPI with a 13-table PostgreSQL schema, Alembic migrations, Firebase token checks and an audit log for admin actions.
- **Live updates:** a watcher follows each session file, stores new entries and pushes them to the app over a WebSocket.
- **Model registry:** an administrator registers, validates and activates a `.joblib` model. The service reloads a file when it changes.
- **App and dashboard:** Flutter for glove users, React with TypeScript for administrators.

The [technical reference](docs/REFERENCE.md) covers the architecture, API, database, configuration and security controls.

## Run it

You need Docker with Compose, and a Firebase project for sign-in.

```bash
git clone https://github.com/Ysm-wld/IntelliGlove.git
cd IntelliGlove
cp .env.example .env          # set POSTGRES_PASSWORD and the Firebase values
docker compose up --build
docker compose exec backend alembic upgrade head   # first run only
```

| Service | Address |
|---|---|
| API and interactive docs | http://localhost:8000/docs |
| Admin dashboard | http://localhost:5173 |
| Inference service | http://localhost:8080 |

`DEVELOPMENT_AUTH_BYPASS` is on by default and accepts the login `testing` / `1234`. Turn it off anywhere other than your own machine.

### Running Services Individually

<details>
<summary><b>Backend (FastAPI)</b></summary>

```bash
cd backend
python -m venv .venv
source .venv/bin/activate         # macOS / Linux
# .venv\Scripts\activate          # Windows

pip install -r requirements.txt -r requirements-dev.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```
</details>

<details>
<summary><b>ML Inference Service</b></summary>

```bash
cd python_ml_service
pip install -r requirements.txt
uvicorn main:app --reload --port 8080
```
</details>

<details>
<summary><b>Admin Dashboard</b></summary>

```bash
cd admin_dashboard
npm ci
npm run dev        # http://localhost:5173
```
</details>

<details>
<summary><b>Flutter Mobile App</b></summary>

```bash
flutter pub get
flutter run        # select connected device or emulator
```

The app discovers the backend URL via `GET /__config`. For physical device testing, ensure the device and backend host share the same LAN.
</details>

Tests cover all three components: `flutter test`, `pytest` in `backend/` against PostgreSQL, and `npm test` in `admin_dashboard/`.

## Limits

- **New signers:** untested. This is the most important open question about the model.
- **Vocabulary:** isolated, right-hand alphabet letters. No words, sentences, two-handed signs or facial expression.
- **Sensors:** the flex sensors wore out under repeated bending and several had to be replaced.
- **Hardware transfer:** a model trained on this glove may need retraining for another one.
- **Deployment:** designed for one host on a local network.
- **Firmware updates:** the endpoint returns release information only; it does not flash a device.

**Next steps:** finish the glove-to-backend link, add windowing and feature extraction to the inference service, record participant IDs so new signers can be tested, then move inference onto the ESP32-S3.

## Team

Graduation project by Ahmed Amir Rusrus, Jasser Medhat Mohamed, Mahmoud Elsamnii, Monica Nabil Mikhael, Shahd Saied Gedawy, Yasmin Walid Abou El-Saad and Youssef Raafat El-Baz, supervised by Dr. Ahmed El-Shaer and Eng. Ahmed Métwall. The project is also hosted at [jassermedhat/IntelliGlove](https://github.com/jassermedhat/IntelliGlove).

## Citation

```bibtex
@thesis{intelliglove2026,
  title     = {IntelliGlove: Wearable Arabic Sign Language Recognition System},
  author    = {Rusrus, Ahmed Amir and Mohamed, Jasser Medhat and Elsamnii, Mahmoud
               and Mikhael, Monica Nabil and Gedawy, Shahd Saied
               and Abou El-Saad, Yasmin Walid and El-Baz, Youssef Raafat},
  year      = {2026},
  type      = {Graduation Project Thesis},
  note      = {Supervised by Dr. Ahmed El-Shaer and Eng. Ahmed Métwall}
}
```
