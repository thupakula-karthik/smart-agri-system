# 🌾 Smart Agri System – IoT-Based Smart Agriculture

A smart agriculture project combining IoT sensor monitoring, automated irrigation control and AI-assisted crop analysis to support data-driven farming.

## ✨ Features

- **Crop Disease Analysis:** Upload crop images for AI-assisted plant health analysis.
- **Environmental Monitoring:** Monitor temperature and humidity.
- **Soil Monitoring:** Collect soil-related sensor readings.
- **IoT Telemetry:** Receive and process sensor information.
- **Smart Irrigation:** Monitor pump status and support automatic or manual pump control.
- **Weather and Safety Monitoring:** Track environmental conditions and sensor alerts.
- **Dashboard:** View collected agriculture data through a web interface.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLite |
| Image Processing | Pillow |
| AI Integration | Google Gemini API |
| HTTP Requests | Requests |
| Server | Gunicorn |
| Frontend | HTML, CSS, JavaScript |
| Hardware | IoT sensors and irrigation control components |

## 🏗️ Project Structure

```text
smart-agri-system/
├── app.py
├── requirements.txt
├── templates/
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

- Python 3.10+
- pip

### 1. Clone the repository

```bash
git clone https://github.com/thupakula-karthik/smart-agri-system.git
cd smart-agri-system
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Set a strong secret key and the required AI API key:

```env
SECRET_KEY=replace_with_a_secure_random_value
GEMINI_API_KEY=your_gemini_api_key
DB_PATH=agri.db
```

Do not commit your `.env` file.

### 5. Run the application

```bash
python app.py
```

Open `http://127.0.0.1:5000` in your browser.

## 🔐 Security Notes

- Use a unique, randomly generated Flask secret key.
- Never expose admin passwords, security PINs or API keys in source code.
- Replace any previously exposed credentials.
- Keep databases containing personal information out of public repositories.
- Use secure authentication and access controls before real-world deployment.

## 🎯 Project Goal

To combine IoT monitoring, intelligent crop analysis and irrigation automation into a practical smart agriculture solution.

## 👨‍💻 Developer

**Thupakula Karthik**

- GitHub: https://github.com/thupakula-karthik
- LinkedIn: https://www.linkedin.com/in/karthikkucet/
- Portfolio: https://thupakulakarthik.netlify.app/

---

*Smart Agriculture through IoT and AI.*
