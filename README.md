<div align="center">

# 🌾 FarmVision AI

### Smart Farmer Advisor — AI-powered crop care in your own language

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Groq](https://img.shields.io/badge/Groq_API-F55036?style=for-the-badge)
![Languages](https://img.shields.io/badge/Languages-8_Indian-2E7D32?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

</div>

---

## 📖 Overview

**FarmVision AI** is a single-file, browser-based agricultural assistant built with **React** and powered by the **Groq Chat Completions API** (`openai/gpt-oss-120b`). It helps Indian farmers:

- Diagnose crop diseases from symptoms and leaf photos
- Ask farming questions by **text or voice** in multiple Indian languages
- View district-level crop analytics and market insights
- Check eligibility for government agricultural schemes
- Share and track disease outbreaks with the local farming community

No build step, no backend, no installation of dependencies. Just open the app and start farming smarter.

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [API Key Setup](#-api-key-setup)
- [App Sections](#-app-sections)
- [Screenshots](#-screenshots)
- [Project Structure](#-project-structure)
- [Security Notes](#-security-notes)
- [Disclaimer](#-disclaimer)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔬 **Disease Diagnosis** | AI diagnosis with confidence %, severity, treatment plan, cost per acre and prevention tips |
| 💬 **Multilingual Assistant** | Auto-detects language and replies in Telugu, Hindi, Tamil, English or mixed |
| 🎤 **Voice Input** | Speech recognition in 8 Indian languages via the Web Speech API |
| 📊 **Crop Analytics** | Yield forecast, market price trend, soil health, NDVI and 7-day weather strip |
| 🏛️ **Scheme Matcher** | Personalised eligibility, estimated benefits and next steps |
| 🗺️ **Community Reports** | Local outbreak feed with severity badges and upvotes |

---

## 🛠 Tech Stack

- **Frontend:** HTML5, JavaScript, React (single-file application)
- **AI Model:** `openai/gpt-oss-120b` via [Groq API](https://console.groq.com)
- **Voice:** Browser Web Speech API
- **Languages supported for voice:** `te-IN`, `hi-IN`, `ta-IN`, `kn-IN`, `ml-IN`, `mr-IN`, `bn-IN`, `en-IN`

---

## 🚀 Getting Started

### Prerequisites

- [VS Code](https://code.visualstudio.com/) with the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension (`ritwickdey.LiveServer`)
- Google Chrome or Microsoft Edge
- A free Groq API key (see below)

### Run Locally

1. Clone the repository and open the `farmvision` folder in VS Code:
   ```bash
   git clone https://github.com/<your-username>/farmvision.git
   cd farmvision
   ```
2. Configure your API key (see [API Key Setup](#-api-key-setup)).
3. Right-click `krishimitra.html` → **Open with Live Server**.
4. Visit:
   ```
   http://127.0.0.1:5500/krishimitra.html
   ```

> 💡 Use `127.0.0.1` or `localhost` rather than opening the file directly. Browsers only allow **microphone voice input** in a secure or local-server context.

---

## 🔑 API Key Setup

An active **Groq API key** is required for all AI features. Your key is **never stored** inside `krishimitra.html`.

### 1. Get a Groq API key

1. Sign in at [console.groq.com](https://console.groq.com).
2. Go to **API Keys → Create API Key**.
3. Copy your `gsk_...` key.

### 2. Provide the key (choose one)

**Option 1 — `env.js` (Recommended)**

Create a file named `env.js` next to `krishimitra.html`:

```js
const GROQ_API_KEY = "YOUR_GROQ_API_KEY_HERE";
```

**Option 2 — Enter it in the browser**

If `env.js` is not found, the app shows an **Add Your Free Groq API Key** banner. Paste your `gsk_...` key and click **Save Key ✓**. The key is kept for the current session only.

---

## 🧭 App Sections

Use the top navigation bar to move between five sections.

### 🔬 Disease Detection
- Choose from **12 Indian crops**: Rice, Tomato, Cotton, Wheat, Chilli, Groundnut, Maize, Sugarcane, Onion, Potato, Brinjal, Okra.
- Describe symptoms in Telugu, Hindi or English, and optionally attach a leaf photo preview.
- Receive: **disease name**, **AI confidence %**, **severity**, **description**, a **4-step chemical treatment plan with doses**, **estimated cost (₹/acre)** and **prevention tips**.

### 💬 AI Assistant *(default view)*
- Multilingual chat advisor with automatic language detection.
- One-click **Quick Questions** for farming practices, irrigation, soil testing, mandi prices and schemes.
- **Voice input** across 8 Indian languages.

### 📊 Analytics
- Select a **crop** and **district** (Guntur, Krishna, Warangal, Karimnagar, Nashik, Pune, Ludhiana, Jaipur, Coimbatore, Mysore).
- Get AI-generated **yield forecast**, **market price and trend**, **best month to sell**, **irrigation countdown**, **NPK levels**, **soil pH**, **NDVI index** and a district-specific **advisory**, plus a 7-day weather strip.

### 🏛️ Schemes
- Covers **PM-KISAN**, **PMFBY**, **Soil Health Card**, **e-NAM**, **Kisan Credit Card** and **RKVY**.
- Enter land size (acres), main crop, annual income and state to see **eligibility**, **estimated annual benefit**, the **priority scheme** and **next steps**.

### 🗺️ Community
- Browse local disease outbreak reports with location, timestamp, severity badge and upvotes.
- Submit new reports (crop, disease/issue, district/location, severity) to the feed.

---

## 📸 Screenshots

### 🔬 Crop Disease Detection
Telugu symptom description plus a leaf image (`rice.jpg`) produces the predicted disease, confidence score, severity, treatment doses, cost in ₹ and prevention tips.

![Crop Disease Detection Output](screenshots/disease-diagnosis.png)

### 💬 Multilingual Voice and Text Assistant
Select **తెలుగు** (or Hindi, Tamil, Kannada, Malayalam, Marathi, Bengali), tap the **🎤** button, describe a harvest or pest problem, and receive practical advice in the same language.

![Telugu Voice Input and AI Response](screenshots/telugu-voice-assistant.png)

### 📊 District-Wise Crop Analytics
Yield forecast, price trend, 7-day weather, NPK soil health, pH, NDVI and advisory in one dashboard.

![Crop Analytics Dashboard](screenshots/crop-analytics.png)

### 🏛️ Government Scheme Eligibility
Matches a farmer's profile against major agricultural schemes and highlights priority actions and expected benefits.

![Government Scheme Eligibility](screenshots/schemes-eligibility.png)

---

## 📁 Project Structure

```text
farmvision/
├── screenshots/
│   ├── disease-diagnosis.png        # Disease detection input and output
│   ├── telugu-voice-assistant.png   # Telugu voice/text input and AI response
│   ├── crop-analytics.png           # District analytics and soil health
│   └── schemes-eligibility.png      # Scheme eligibility results
├── krishimitra.html                 # Main app (HTML + React + Groq API integration)
├── rice.jpg                         # Sample leaf image for testing diagnosis
├── env.js                           # Local-only API key file (Git-ignored)
├── .gitignore                       # Excludes env.js / .env from commits
└── README.md                        # Project documentation
```

---

## 🔒 Security Notes

> ⚠️ **Never commit or upload `env.js` to GitHub.**

- `env.js` is listed in `.gitignore`, so Git ignores it automatically.
- Manual uploads through the GitHub web interface (drag-and-drop) **do not respect `.gitignore`**. Double-check your files before uploading.
- Because this is a client-side app, any key loaded into the browser is visible to that browser's user. Use a personal, rate-limited key and rotate it immediately if it is ever exposed.
- If you accidentally publish a key, revoke it at [console.groq.com](https://console.groq.com) and create a new one.

---

## ⚠️ Disclaimer

FarmVision AI provides AI-generated suggestions for **informational purposes only**. Disease diagnoses, chemical doses, costs, market prices, yield forecasts and scheme eligibility may be inaccurate. Always verify with a local agricultural officer, Krishi Vigyan Kendra (KVK) or an official source before applying pesticides, making financial decisions or applying for schemes.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

Add your preferred license here (for example, MIT) and include a `LICENSE` file in the repository.

---

<div align="center">

Made with 🌱 for Indian farmers

</div>
