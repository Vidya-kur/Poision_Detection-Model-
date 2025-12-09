# 🛡️ AI-Powered Data Threat Detector

An intelligent cybersecurity anomaly detection system that combines **Google Gemini AI** for threat analysis and **Reinforcement Learning** for automated decision-making. The system provides real-time network log analysis, threat classification, and automated alerting through Telegram integration.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Models & Algorithms](#models--algorithms)

## 🎯 Overview

This project implements a **hybrid AI system** for cybersecurity threat detection that:

- **Analyzes** network logs and error messages using Google Gemini 2.5 Flash model
- **Classifies** threats as "Anomaly" or "Normal" using advanced NLP capabilities
- **Makes decisions** using Reinforcement Learning based on risk levels
- **Sends alerts** automatically via Telegram when critical threats are detected
- **Provides** a user-friendly Streamlit web interface for real-time monitoring

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Streamlit Web Interface                    │
│                    (User Input & Visualization)                   │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Anomaly Detection Module                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Google Gemini 2.5 Flash Model                            │  │
│  │  • NLP-based log analysis                                 │  │
│  │  • Threat pattern recognition                             │  │
│  │  • Binary classification (Anomaly/Normal)                 │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
                    ┌────────────────┐
                    │  Anomaly?      │
                    └───┬────────┬───┘
                        │        │
                   Yes  │        │  No
                        │        │
                        ▼        ▼
        ┌───────────────────────────────┐
        │  Reinforcement Learning Agent │
        │  ┌─────────────────────────┐  │
        │  │ CyberSecurityEnv        │  │
        │  │ • States: Low/Med/High  │  │
        │  │ • Actions: Mitigate/    │  │
        │  │           Alert         │  │
        │  │ • Reward Function      │  │
        │  └─────────────────────────┘  │
        └───────────┬───────────────────┘
                    │
                    ▼
        ┌───────────────────────────┐
        │   Decision: Alert?        │
        └───────────┬───────────────┘
                    │
                    ▼
        ┌───────────────────────────┐
        │   Telegram Bot API        │
        │   (Real-time Alerts)      │
        └───────────────────────────┘
```

### Architecture Components

1. **Frontend Layer**: Streamlit-based web interface for user interaction
2. **AI Detection Layer**: Google Gemini 2.5 Flash for intelligent threat analysis
3. **Decision Layer**: Reinforcement Learning environment for automated response
4. **Notification Layer**: Telegram integration for instant alerts

## ✨ Features

- 🔍 **Intelligent Threat Detection**: Uses Google Gemini 2.5 Flash for advanced NLP-based log analysis
- 🤖 **RL-Based Decision Making**: Automated response selection using reinforcement learning
- 📱 **Real-time Alerts**: Instant Telegram notifications for critical threats
- 🎨 **User-Friendly Interface**: Clean, intuitive Streamlit dashboard
- 🔒 **Secure Configuration**: Environment variables for API key management
- ⚡ **Fast Processing**: Optimized for real-time threat detection

## 🛠️ Technology Stack

### Core Technologies
- **Python 3.12+**: Primary programming language
- **Streamlit**: Web application framework for UI
- **Google Gemini 2.5 Flash**: Large Language Model for anomaly detection
- **NumPy**: Numerical computing for RL environment
- **Python-dotenv**: Environment variable management

### APIs & Services
- **Google Generative AI API**: For threat analysis
- **Telegram Bot API**: For alert notifications

### Machine Learning
- **Reinforcement Learning**: Custom RL environment for decision-making
- **NLP (Natural Language Processing)**: Via Gemini for log analysis

## 📁 Project Structure

```
Data-Poisoning-Detection-Federated-Models-/
│
├── app.py                 # Main Streamlit application
├── .env                   # Environment variables (API keys) - NOT COMMITTED
├── .gitignore            # Git ignore file
├── README.md             # Project documentation
├── Logo.png              # Application logo
│
├── venv/                 # Python virtual environment (not committed)
│   └── ...
│
└── requirements.txt      # Python dependencies (if exists)
```

### Key Files Explained

- **`app.py`**: Main application file containing:
  - Streamlit UI components
  - `detect_anomaly()`: Gemini AI integration for threat detection
  - `CyberSecurityEnv`: RL environment class
  - `send_telegram_alert()`: Telegram notification function
  - `rl_decision()`: RL-based decision making logic

- **`.env`**: Contains sensitive credentials (excluded from git):
  ```
  GEMINI_API_KEY=your_api_key_here
  TELEGRAM_BOT_TOKEN=your_bot_token
  TELEGRAM_CHAT_ID=your_chat_id
  ```

## 🚀 Installation

### Prerequisites
- Python 3.12 or higher
- Google Gemini API key
- Telegram Bot Token (optional, for alerts)

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vidya-kur/Data-Poisoning-Detection-Federated-Models-.git
   cd Data-Poisoning-Detection-Federated-Models-
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install streamlit google-generativeai numpy python-dotenv requests
   ```

4. **Create `.env` file**
   ```bash
   touch .env
   ```
   Add your credentials:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   TELEGRAM_BOT_TOKEN=your_telegram_bot_token
   TELEGRAM_CHAT_ID=your_telegram_chat_id
   ```

5. **Run the application**
   ```bash
   streamlit run app.py
   ```

6. **Access the application**
   - Open your browser to `http://localhost:8501`

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the root directory with:

```env
# Required
GEMINI_API_KEY=AIzaSy...your_key_here

# Optional (for Telegram alerts)
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
```

### Getting API Keys

1. **Google Gemini API Key**:
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Copy to `.env` file

2. **Telegram Bot Token** (Optional):
   - Message [@BotFather](https://t.me/botfather) on Telegram
   - Create a new bot with `/newbot`
   - Copy the token to `.env`
   - Get your Chat ID from [@userinfobot](https://t.me/userinfobot)

## 📖 Usage

1. **Start the application**
   ```bash
   streamlit run app.py
   ```

2. **Enter network log or error message** in the text area

3. **Click "🔍 Predict"** to analyze

4. **View results**:
   - **Anomaly detected**: System shows risk level and RL decision
   - **Normal**: System confirms no threat

5. **Automatic alerts**: If RL decides to "Alert", a Telegram message is sent automatically

### Example Inputs

**Anomaly Example:**
```
ERROR: Multiple failed login attempts from IP 192.168.1.100
Unauthorized access attempt detected
Port scanning activity on port 22
```

**Normal Example:**
```
INFO: User successfully logged in
System backup completed successfully
Regular scheduled maintenance
```

## 🔬 How It Works

### 1. Anomaly Detection Pipeline

```
User Input (Log/Error Message)
    ↓
Google Gemini 2.5 Flash Model
    ↓
NLP Analysis & Pattern Recognition
    ↓
Classification: "Anomaly" or "Normal"
```

**Process:**
- User submits network log or error message
- Gemini model analyzes text using advanced NLP
- Model identifies security patterns, attack signatures, suspicious activities
- Returns binary classification

### 2. Reinforcement Learning Decision System

When an anomaly is detected:

```
Anomaly Detected
    ↓
Risk Level Assessment (Low/Medium/High)
    ↓
RL Environment (CyberSecurityEnv)
    ↓
Action Selection (Mitigation/Alert)
    ↓
Reward Calculation
    ↓
Execute Action
```

**RL Components:**
- **States**: `["Low-Risk", "Medium-Risk", "High-Risk"]`
- **Actions**: `["Mitigation", "Alert"]`
- **Reward Function**:
  - +10: Low-Risk + Mitigation
  - +15: High-Risk + Alert
  - -5: Mismatched action

### 3. Alert System

```
RL Decision: "Alert"
    ↓
Telegram Bot API Call
    ↓
Message Formatting (Markdown)
    ↓
Send to Security Team
    ↓
User Notification in UI
```

## 🧠 Models & Algorithms

### 1. Google Gemini 2.5 Flash

**Purpose**: Natural Language Understanding for threat detection

**Capabilities**:
- Advanced NLP for log analysis
- Pattern recognition in unstructured text
- Context-aware threat classification
- Fast inference for real-time processing

**Why Gemini 2.5 Flash?**
- Optimized for speed and efficiency
- Excellent at understanding security-related text
- Low latency for real-time applications
- Cost-effective for production use

### 2. Reinforcement Learning Environment

**Class**: `CyberSecurityEnv`

**Design**:
```python
States: ["Low-Risk", "Medium-Risk", "High-Risk"]
Actions: ["Mitigation", "Alert"]
Reward Function: Context-dependent scoring
```

**Decision Logic**:
- Maps risk states to appropriate actions
- Optimizes response based on threat severity
- Learns optimal action selection over time

**Future Enhancement**: Can be extended with Q-Learning, DQN, or Policy Gradient methods

### 3. Integration Architecture

- **Synchronous Processing**: Real-time threat detection
- **API-Based Communication**: RESTful integration with external services
- **Event-Driven Alerts**: Triggered notifications on threat detection

## 🔒 Security Considerations

- ✅ API keys stored in `.env` (not committed)
- ✅ `.gitignore` configured properly
- ✅ No hardcoded credentials
- ✅ Secure API communication (HTTPS)
- ⚠️ Consider adding rate limiting
- ⚠️ Implement input validation
- ⚠️ Add authentication for production

## 🚧 Future Enhancements

- [ ] Implement proper RL training algorithm (Q-Learning)
- [ ] Add database for threat history
- [ ] Multi-class threat classification
- [ ] Real-time dashboard with analytics
- [ ] Integration with SIEM tools
- [ ] Support for multiple log formats
- [ ] Automated threat response actions
- [ ] Machine learning model fine-tuning
- [ ] Distributed processing for large-scale logs

## 📝 License

This project is open source and available for educational purposes.

## 👥 Contributors

- **Vidya-kur** - Project Maintainer

## 📞 Support

For issues, questions, or contributions, please open an issue on the GitHub repository.

---

**Built with ❤️ using Streamlit, Google Gemini AI, and Reinforcement Learning**
