<div align="center">

# 🛡️ AI-Driven Intrusion Detection System
### Real-time Monitoring • AI-powered Threat Detection • Interactive Analytics Dashboard

<p align="center">
<img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python">
<img src="https://img.shields.io/badge/Flask-API-black?logo=flask">
<img src="https://img.shields.io/badge/Streamlit-Dashboard-red?logo=streamlit">
<img src="https://img.shields.io/badge/Scikit--Learn-IsolationForest-orange?logo=scikitlearn">
<img src="https://img.shields.io/badge/Status-Active-success">
<img src="https://img.shields.io/badge/License-MIT-green">
</p>

A hybrid Intrusion Detection System (IDS) that combines **Deterministic Finite Automata (DFA)** based signature detection with **Isolation Forest Machine Learning** for anomaly detection, featuring a **real-time Streamlit dashboard**, **REST API**, and **security analytics**.

</div>

---

# 📖 Overview

Cybersecurity threats continue to evolve rapidly, making traditional signature-based detection insufficient for identifying sophisticated attacks.

This project introduces a **Hybrid Intrusion Detection System** that combines:

- 🔍 Signature-based Detection (DFA)
- 🤖 AI-powered Anomaly Detection
- 📊 Interactive Security Dashboard
- 🌐 REST API for Alert Management
- ⚡ Real-time Monitoring

The system detects both **known attack signatures** and **previously unseen anomalies**, making it suitable for modern network security monitoring.

---

# ✨ Features

## 🔐 Signature-Based Detection

- DFA implementation
- Pattern matching
- Multiple attack signatures
- Fast deterministic detection
- Low computational overhead

---

## 🤖 AI-Based Detection

Uses **Isolation Forest** from Scikit-Learn for anomaly detection.

Features extracted include:

- Character distribution
- Word statistics
- Special character frequency
- Numeric content
- Text complexity
- Upper/lower case ratios
- Entropy-like measurements

---

## 📊 Interactive Dashboard

Built using **Streamlit**

Dashboard includes:

- Real-time alerts
- Threat severity monitoring
- Security analytics
- Live statistics
- Interactive graphs
- Threat distribution
- System health monitoring

---

## 🌐 REST API

Flask API supports:

- Retrieve alerts
- View individual alerts
- JSON responses
- Integration with external applications

---

## ⚡ Real-Time Processing

The application processes incoming traffic continuously and performs:

1. DFA Pattern Matching
2. Feature Extraction
3. AI Prediction
4. Threat Classification
5. Alert Generation
6. Dashboard Update

---

# 🏗 System Architecture

```text
                  Network Traffic
                        │
                        ▼
            ┌─────────────────────┐
            │ Traffic Processing  │
            └──────────┬──────────┘
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼

 Signature Detection          AI Detection
   (DFA Engine)          (Isolation Forest)

        │                             │
        └──────────────┬──────────────┘
                       ▼

             Threat Correlation Engine
                       │
                       ▼

          Threat Severity Classification
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼

 REST API                     Streamlit Dashboard
        │                             │
        └──────────────┬──────────────┘
                       ▼

              Security Alerts & Analytics
```

---

# 📂 Project Structure

```
AI-Driven-Intrusion-Detection-System/
│
├── ai_module.py
├── api.py
├── dfa_engine.py
├── main.py
├── streamlit_app.py
├── kafka_consumer.py
├── kafka_producer.py
├── performance_comparison.py
├── generate_test_data.py
├── start_services.py
│
├── models/
│   └── anomaly_model.pkl
│
├── data/
│   └── sample_traffic.txt
│
└── documentation/
```

---

# 🧠 Detection Workflow

### Step 1

Incoming network traffic is received.

↓

### Step 2

DFA Engine scans for known attack signatures including:

- Attack
- Unauthorized Access
- Malware
- Ransomware
- Brute Force
- Injection
- Phishing
- Session Hijacking
- DDoS
- Zero-Day Indicators

↓

### Step 3

Isolation Forest extracts statistical features from traffic.

↓

### Step 4

Machine Learning predicts whether traffic is anomalous.

↓

### Step 5

Threat severity is calculated.

↓

### Step 6

Alert is generated and displayed on dashboard.

---

# 🚨 Threat Severity Levels

| Severity | Description |
|-----------|-------------|
| 🟢 LOW | Normal traffic |
| 🟡 MEDIUM | Suspicious behaviour |
| 🟠 HIGH | Confirmed malicious activity |
| 🔴 CRITICAL | Multiple detections or severe attacks |

---

# 🛠 Technologies Used

| Category | Technologies |
|-----------|--------------|
| Language | Python |
| Machine Learning | Scikit-Learn |
| Algorithm | Isolation Forest |
| Dashboard | Streamlit |
| API | Flask |
| Visualization | Plotly |
| Data Analysis | Pandas |
| Numerical Computing | NumPy |
| Model Storage | Joblib |
| Monitoring | psutil |
| Logging | Python Logging |

---

# ⚙ Installation

Clone repository

```bash
git clone https://github.com/ssdafeef/AI-Driven-Intrusion-Detection-System---Real-time-Monitoring---Analytics.git

cd AI-Driven-Intrusion-Detection-System---Real-time-Monitoring---Analytics
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶ Running the Project

## Start Detection Engine

```bash
python main.py
```

---

## Start API

```bash
python api.py
```

---

## Launch Dashboard

```bash
streamlit run streamlit_app.py
```

---

# 📡 REST API

## Get All Alerts

```
GET /alerts
```

---

## Get Single Alert

```
GET /alerts/{id}
```

---

Responses are returned in JSON format.

---

# 📊 Dashboard

The Streamlit dashboard provides:

- Live Threat Feed
- Alert Timeline
- Severity Distribution
- Security Statistics
- Performance Metrics
- Interactive Visualizations
- System Monitoring

---

# 🤖 Machine Learning

Algorithm Used

```
Isolation Forest
```

Advantages

- Unsupervised Learning
- Detects Unknown Attacks
- Fast Prediction
- No Labelled Dataset Required
- Suitable for Real-time Detection

---

# 🔍 Signature Detection

The DFA Engine provides deterministic pattern matching for common attack signatures.

Benefits include:

- Extremely fast lookup
- Predictable execution time
- Low memory usage
- Accurate signature matching

---

# 📈 Security Analytics

The system provides analytics including:

- Total Threats Detected
- AI Detected Threats
- Signature Matches
- Threat Severity Distribution
- Detection Timeline
- Processing Statistics

---

# ⚡ Performance Highlights

✔ Hybrid Detection Approach

✔ Real-Time Monitoring

✔ Interactive Dashboard

✔ RESTful API

✔ Modular Architecture

✔ Machine Learning Integration

✔ Scalable Design

✔ Easy Deployment

---

# 🔮 Future Improvements

- Deep Learning Detection Models
- Network Packet Capture Integration
- Docker Deployment
- Kubernetes Support
- SIEM Integration
- Email Notifications
- SMS Alerts
- Threat Intelligence Feeds
- Cloud Deployment
- Authentication & Role-Based Access

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository

2. Create a feature branch

```
git checkout -b feature-name
```

3. Commit changes

```
git commit -m "Added new feature"
```

4. Push changes

```
git push origin feature-name
```

5. Open a Pull Request

---

# 👨‍💻 Author

**Afeef Ahmed Shaik**

B.Tech Computer Science (AI & ML)

- AI & Machine Learning
- Cybersecurity
- Full Stack Development
- Data Analytics

GitHub:
https://github.com/ssdafeef

---

# ⭐ If you found this project useful

Give the repository a ⭐ and support the project!

---

## 📜 License

This project is licensed under the MIT License.
