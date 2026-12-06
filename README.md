# AI Health Advisor

**A prototype personal wellness dashboard combining activity and nutrition tracking, sleep monitoring, computer vision, and IoT automation.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-Computer%20Vision-FF6F00?logo=tensorflow&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white) ![Node--RED](https://img.shields.io/badge/Node--RED-IoT-8F0000?logo=nodered&logoColor=white)

## Overview

## Project Demo

Watch the video demonstration of AI Health Advisor to explore
its core features, user interface, and AI-powered health
monitoring capabilities.

[![AI Health Advisor Demo](https://img.youtube.com/vi/vIFJKAH0vK0/maxresdefault.jpg)](https://www.youtube.com/watch?v=vIFJKAH0vK0)

[Watch the full demonstration on YouTube](https://www.youtube.com/watch?v=vIFJKAH0vK0)

AI Health Advisor is a multi-component wellness application that brings together user profiles, nutrition planning, meal logging, sleep records, activity summaries, and visualization in a Streamlit interface. An optional computer-vision module uses a webcam and a TensorFlow image classifier to identify registered users during a sleep-monitoring session. The repository also includes a Node-RED workflow and Arduino firmware for a hardware-assisted automation prototype.

**Project status:** Academic/prototype implementation. The repository has not been validated as a production deployment or a medical device.

> **Health and privacy notice:** This project is for educational and wellness-tracking purposes only; it does not provide medical diagnoses or treatment. The prototype processes personal profile information and facial images. Use only consented test data and avoid exposing it to the public internet without appropriate security and privacy controls.

## Features

| Module | Implementation |
| --- | --- |
| Accounts and profiles | User registration/login, profile creation, editable physical measurements and wellness goals |
| Sleep monitoring | Start/end sleep sessions, record sleep duration, and integrate face-detection duration with stored sleep data |
| Face recognition | Upload labeled face images; train a TensorFlow/Keras transfer-learning classifier; infer identities from webcam frames |
| Nutrition planner | Estimate basal metabolic rate (BMR), distribute a calorie target across meals, and select meals from a MySQL dataset |
| Nutrition tracker | Record meals and daily calorie intake |
| Statistics | Plot recent sleep and calorie history with Plotly |
| Exercise and activity | Exercise page and activity/step-related UI components |
| IoT prototype | Node-RED workflow plus Arduino serial commands controlling an LED and buzzer |

**Important distinction:** The nutrition planner uses formula-based calorie calculations and database lookups; the machine-learning model in this repository is used for face classification, not medical recommendations.

## Technology stack

- **Application:** Python, Streamlit
- **Computer vision / ML:** TensorFlow/Keras, InceptionV3 transfer learning, OpenCV, Pillow, NumPy
- **Data and visualization:** MySQL, pandas, Plotly
- **IoT integration:** Node-RED, Arduino, serial communication

## Architecture

```text
                        +-----------------------+
                        |  Streamlit interface  |
                        |        app.py         |
                        +-----------+-----------+
                                    |
                 +------------------+-------------------+
                 |                  |                   |
          Profile / meals     Sleep tracking     Statistics / activity
                 |                  |                   |
                 +------------------+-------------------+
                                    |
                               MySQL (iot)

          Webcam --> OpenCV face detection --> TensorFlow classifier
                                        |
                                  Session data

          Node-RED workflow <--> Arduino serial interface
                                  |           |
                                 LED        Buzzer
```

The vision process, Streamlit interface, database, and IoT workflow have separate setup and runtime requirements. The diagram illustrates their logical roles, not a guaranteed out-of-the-box integration.

## Repository structure

```text
AIHealthAdvisor/
├── app.py                    # Streamlit entry point and navigation
├── pages/                    # Login, profiles, sleep, nutrition and analytics
├── faceDetect.py             # Webcam capture and face classification
├── ciot_app_model.py         # Transfer-learning model training
├── ciot_detect.py            # Alternative/legacy detection script
├── my_model.hdf5             # Committed trained model artifact
├── datasets/                 # Training and testing images
├── mysql_createdb.py         # Database initialization script
├── mysqlcheck.py             # Simple database connectivity check
├── MySQL Database/           # SQL database assets
├── Node-RED/currentFlow.json # Exported IoT automation flow
├── Arduino/arduino.cpp       # Serial-controlled LED/buzzer firmware
├── runscript.py              # Starts Streamlit and camera processes
└── tempData.json             # Local session information (sensitive)
```

## Getting started

### Prerequisites

- Python 3 and `pip` (use a Python version compatible with the selected TensorFlow release)
- A local MySQL server
- A webcam for face monitoring (optional for dashboard-only use)
- Node.js and Node-RED for IoT workflows (optional)
- An Arduino-compatible board, LED, buzzer, and button for hardware testing (optional)

> The repository does **not** currently provide a pinned `requirements.txt` or a verified one-command installation. Setup below is based on the imports and entry points in the source code; additional compatibility adjustments may be necessary.

### 1. Clone and create a virtual environment

```bash
git clone https://github.com/SuMyatMyatHtay/AIHealthAdvisor.git
cd AIHealthAdvisor
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 2. Install Python dependencies

```bash
python -m pip install --upgrade pip
python -m pip install streamlit mysql-connector-python pandas plotly tensorflow opencv-python pillow numpy
```

These are the core imported third-party libraries, **not** a tested, version-locked dependency set.

### 3. Prepare MySQL

The existing code expects a local MySQL server and the following connection parameters:

```text
Host:     localhost
User:     root
Password: (empty)
Database: iot
```

Create or initialize the required schema using the repository's database assets and initialization script:

```bash
python mysql_createdb.py
python mysqlcheck.py
```

**Security warning:** An empty root password is a prototype configuration, not a recommended production setup. The application currently hard-codes connection settings across several files. Before running with real data, create a least-privilege application account and replace the hard-coded connection settings consistently throughout the application. Review `mysql_createdb.py` and `MySQL Database/` before running initialization because database setup scripts may create or populate tables.

### 4. Launch the Streamlit dashboard

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit (typically `http://localhost:8501`). Register, sign in, and complete the user profile before exploring the dashboard.

### 5. Optional: enable webcam recognition

`faceDetect.py` currently loads the model from an **absolute Windows path**:

```python
tf.keras.models.load_model(r'C:\Python\AIHealthAdvisor\my_model.hdf5')
```

Update this to a path relative to your cloned repository before starting webcam monitoring, for example:

```python
model_path = os.path.join(os.path.dirname(__file__), "my_model.hdf5")
model = tf.keras.models.load_model(model_path)
```

The camera module also expects `tempData.json` to contain the signed-in user's ID and username, and it uses the names of folders inside `datasets/test/` as classification labels. For the combined launcher:

```bash
python runscript.py
```

`runscript.py` starts the Streamlit and webcam processes. This path has not been independently smoke-tested here; webcam permissions, model/version compatibility, and the training dataset may require additional setup.

### 6. Optional: run the IoT workflow

1. Start Node-RED and import `Node-RED/currentFlow.json`.
2. Review and configure the flow's nodes, credentials, connections, and serial port for your machine.
3. Upload `Arduino/arduino.cpp` to an Arduino-compatible board, using the wiring defined in the sketch (LED on pin 7, button on pin 8, buzzer on pin 9).
4. Connect the board by USB/serial, then test the flow with the configured hardware.

The Arduino sketch sends button state over serial and accepts `ON`/`OFF` commands to control its LED and buzzer. Hardware and flow execution are not verified by this README rewrite.

## Model implementation

`ciot_app_model.py` defines a face-classification training workflow built on an **ImageNet-pretrained InceptionV3** backbone. The script freezes the pretrained layers and attaches a custom classification head with a dense layer, dropout, and softmax output. It uses image augmentation and a training/validation split, then saves the resulting model to `my_model.hdf5`.

The webcam pipeline in `faceDetect.py` uses OpenCV's Haar cascade to locate faces and a Keras model to classify a captured image against known dataset classes. Model accuracy, false-acceptance rates, generalization, and suitability for real-world identification have **not been established** in the repository documentation.

## Limitations and security considerations

- **Prototype authentication:** Passwords are currently hashed with plain SHA-256 rather than a dedicated password hashing algorithm such as Argon2 or bcrypt.
- **Local session file:** `tempData.json` contains user identifiers and is stored locally; it is not suitable as a secure multi-user session mechanism.
- **Database credentials:** The MySQL configuration is repeated and hard-coded; a secure deployment should use environment variables or a secrets manager and a restricted database user.
- **Path portability:** Webcam model loading uses a machine-specific absolute Windows path.
- **Reproducibility:** Dependencies are not pinned, and no automated test suite or CI workflow is documented.
- **Face data:** Facial images are biometric-sensitive data; obtain consent, define retention/deletion rules, and avoid committing real user images or identifying session files.
- **Wellness calculations:** BMR-based meal targets are simplified estimates and are not individualized medical or dietary guidance.

## Suggested next steps

- Centralize database configuration and remove embedded credentials.
- Replace the file-based session mechanism and strengthen password storage.
- Add a lockfile or pinned requirements, automated tests, and CI.
- Make model and dataset paths configurable and document evaluation metrics.
- Separate model training from application runtime; define a reproducible sample dataset.
- Document and validate the Node-RED flow's dependencies and hardware wiring.

## Contributors

See the [repository's commit history](https://github.com/SuMyatMyatHtay/AIHealthAdvisor/commits/main) for recorded contributions. If this was a team project, add the team members and their verified responsibilities here.

## License

No license file is currently included in the repository. All rights remain with the respective copyright holders unless a license is added.
