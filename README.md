<div align="center">

# 🌱 Smart Agri System
### IoT MONITORING • AI-ASSISTED CROP INSIGHTS • SMART IRRIGATION

**An agriculture technology prototype combining connected sensors, crop analysis and irrigation control.**

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![IoT](https://img.shields.io/badge/IoT-Smart_Agriculture-16A34A?style=for-the-badge)](#)

</div>

---

## 🎬 The idea

Agriculture depends on timely observations of crop and environmental conditions. This project explores how IoT sensing, AI-assisted image analysis and irrigation controls can work together to support more informed farm monitoring.

## ✨ System capabilities

- 🌡️ **Environmental monitoring:** Collect temperature and humidity information.
- 🌱 **Soil monitoring:** Gather soil-related sensor readings.
- 🩺 **Crop image analysis:** Request AI-assisted crop health suggestions.
- 💧 **Smart irrigation:** Monitor pump status and support automatic or manual control.
- 📡 **IoT telemetry:** Receive sensor information for application use.
- 📊 **Web dashboard:** View agriculture-related information in one interface.
- ☀️ **Solar connection concept:** Include solar power as part of the smart agriculture system design.

## 🧭 Operational workflow

```mermaid
flowchart TD
    S["Field Sensors"] --> MCU["IoT Controller"]
    SOL["Solar Power System"] --> P["Power Management"]
    P --> MCU
    MCU --> DATA["Sensor Readings"]
    DATA --> APP["Flask Application"]
    IMG["Crop Image"] --> AI["AI Crop Analysis Service"]
    AI --> APP
    APP --> DASH["Web Dashboard"]
    APP --> CTRL["Irrigation Control Logic"]
    CTRL --> PUMP["Pump / Relay"]
```

## 🏗️ Software overview

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLite |
| AI integration | Google Gemini API |
| Image handling | Pillow |
| HTTP communication | Requests |
| Server | Gunicorn |
| Frontend | HTML, CSS, JavaScript |
| Hardware concept | Sensors, controller and irrigation components |

## 🗂️ Repository structure

```text
smart-agri-system/
├── app.py
├── requirements.txt
├── templates/
├── .gitignore
└── README.md
```

## 🚀 Run locally

**Requirements:** Python 3.10+ and pip.

```bash
git clone https://github.com/thupakula-karthik/smart-agri-system.git
cd smart-agri-system
python -m venv .venv
```

Activate on Windows:

```cmd
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Set required configuration in your environment (do not commit secrets):

```text
SECRET_KEY=use_a_secure_random_value
GEMINI_API_KEY=your_api_key
DB_PATH=agri.db
```

Run:

```bash
python app.py
```

Open `http://127.0.0.1:5000`.

## 🔐 Safety and security

- Use a unique, strong Flask secret key.
- Keep API keys and passwords out of source control.
- Do not publish databases containing personal information.
- Validate sensor inputs and protect control endpoints before deployment.
- Have electrical and pump-control wiring reviewed by a qualified person.

## 👨‍💻 Developer

**Thupakula Karthik** · [GitHub](https://github.com/thupakula-karthik) · [LinkedIn](https://www.linkedin.com/in/karthikkucet/)

---

<div align="center">

**Connecting agriculture with practical IoT ideas.** 🌾

</div>
