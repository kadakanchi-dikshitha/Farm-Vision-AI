# 🌾 Farm Vision AI – AI Farmer Assistant

**A multilingual, voice-enabled AI assistant that gives Indian farmers practical agricultural advice in their own language.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Claude API](https://img.shields.io/badge/Powered%20by-Claude%20API-D97757)
![Languages](https://img.shields.io/badge/Languages-8-green)

---

## 📖 Overview

Many farmers in India lack quick access to agronomy experts, up-to-date information on government schemes, or advice in their mother tongue. **AI Farmer Assistant** is a lightweight, single-page web application that fixes this by combining:

- A large language model (Anthropic's Claude) for AI-generated agricultural guidance
- **Voice input** so farmers can speak instead of type
- **Voice output** so answers can be read aloud
- Support for **8 Indian languages**

The whole app is a single `farmer_assistant.html` file with no build step, no framework, and no dependencies to install.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🌐 **8 languages** | English, Hindi, Telugu, Tamil, Marathi, Kannada, Gujarati, Punjabi |
| 🎤 **Voice input** | Speak your question using the browser's Speech Recognition API, in the selected language's locale |
| 🔊 **Voice output** | Listen to any answer with Text-to-Speech, with a start/stop toggle |
| ⚡ **Quick questions** | One-tap prompts for common topics, pre-translated into every supported language |
| 💬 **Chat history** | Timestamped conversation, newest first, with a one-click clear |
| 🧠 **Domain-tuned AI** | A custom system prompt focuses the model on Indian agriculture |
| 📱 **Responsive UI** | Works on desktop, tablet and mobile |
| 📞 **Helpline** | Kisan Call Center number (1800-180-1551) shown in the footer |

### Topics covered

- 🌿 **Crop disease and pest control**: identification, organic and chemical treatments
- 💊 **Fertilizer guidance**: schedules and doses per acre
- 💰 **Market information**: MSP, selling strategy, e-NAM
- 💧 **Irrigation**: drip and sprinkler methods, PMKSY subsidies
- 🏛️ **Government schemes**: PM-KISAN, PMFBY (crop insurance), KCC, Soil Health Card, PM-KUSUM, PKVY
- 🌱 **Organic farming**: getting started and certification
- 🪨 **Soil health**: testing and improvement
- 🌦️ **Weather and seasons**: Kharif, Rabi and Zaid cropping patterns

---

## 🖥️ Demo Workflow

1. **Choose a language** for the response (the AI answers *only* in this language, whatever language you type in).
2. **Ask a question** by typing, speaking (🎤), or tapping a Quick Question button.
3. Click **Get Answer** (or press `Ctrl + Enter`).
4. Read the formatted answer, or press **🔊 Speak** to hear it.

---

## 🏗️ How It Works

```
┌────────────┐   text / voice   ┌──────────────────┐   POST /v1/messages   ┌─────────────┐
│   Farmer   │ ───────────────► │  Browser (HTML/  │ ────────────────────► │  Claude API │
│            │ ◄─────────────── │  CSS/JavaScript) │ ◄──────────────────── │  (Anthropic)│
└────────────┘  text + speech   └──────────────────┘   answer in language  └─────────────┘
                                   │            ▲
                          Web Speech API   Speech Synthesis
                          (voice input)    (voice output)
```

1. **Language selection** sets both the AI response language and the voice locale (e.g. `hi-IN`, `te-IN`, `ta-IN`).
2. **System prompt** instructs Claude to act as an expert Indian farming advisor, answer strictly in the selected language, and include quantities, costs in ₹, and helpline numbers where relevant.
3. **Voice input** uses the browser's `SpeechRecognition` / `webkitSpeechRecognition` API.
4. **Voice output** uses `speechSynthesis`, matching an installed voice to the selected language and truncating very long answers to 1,500 characters.
5. **Rendering** escapes HTML for safety, then converts `**bold**`, `*italic*` and line breaks for display.

---

## 🧰 Tech Stack

- **Frontend:** HTML5, CSS3 (custom properties, Grid, Flexbox), vanilla JavaScript (ES6+)
- **AI:** Anthropic Claude via the Messages API (`claude-sonnet-4-20250514`, `max_tokens: 1000`)
- **Browser APIs:** Web Speech API (recognition and synthesis)
- **Fonts:** Google Fonts, *Baloo 2* and *Hind*

---

## 🚀 Getting Started

### Prerequisites

- A modern browser. **Google Chrome or Microsoft Edge** is recommended for voice features.
- An [Anthropic API key](https://console.anthropic.com/) (see the important note below).
- A microphone, if you want voice input.

### Run locally

```bash
# 1. Clone the repository
git clone https://github.com/kadakanchi-dikshitha/Farm-Vision-AI.git
cd Farm-Vision-AI

# 2. Serve the file (voice input needs http://localhost or https)
python3 -m http.server 8000

# 3. Open in your browser
# http://localhost:8000/farmer_assistant.html
```

> 💡 Microphone access is blocked on plain `file://` pages in many browsers, so use a local server as shown above.

---

## 🔐 Important: API Key & Security

The current code calls `https://api.anthropic.com/v1/messages` **directly from the browser without an API key**. That works only in environments that inject credentials automatically (such as a Claude artifact preview). **When hosted on GitHub Pages or run locally, the request will be rejected.**

> ⚠️ **Never put your Anthropic API key in front-end code.** Anyone who opens the page can read it from the browser's dev tools and use it at your expense.

### Optional future improvement: Backend proxy

Keep the key on a server and have the front end call your proxy instead.

**1. Example proxy (Node.js + Express):**

```js
// server.js
import express from "express";

const app = express();
app.use(express.json());
app.use(express.static("public")); // put farmer_assistant.html in /public

app.post("/api/ask", async (req, res) => {
  const { system, question } = req.body;
  const r = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": process.env.ANTHROPIC_API_KEY,
      "anthropic-version": "2023-06-01",
    },
    body: JSON.stringify({
      model: "claude-sonnet-4-20250514",
      max_tokens: 1000,
      system,
      messages: [{ role: "user", content: question }],
    }),
  });
  res.status(r.status).json(await r.json());
});

app.listen(3000, () => console.log("Running on http://localhost:3000"));
```

 
**2. Run it:**

First, configure `package.json` with:

```json
{
  "type": "module"
}
```

Install the required dependencies:

```bash
npm init -y
npm install express
```

For Windows PowerShell, set your API key and start the server:

```powershell
$env:ANTHROPIC_API_KEY="your-key-here"
node server.js
```




**3. Point the front end at your proxy.** In `farmer_assistant.html`, inside `sendQuestion()`, change the `fetch` call to:

```js
const response = await fetch('/api/ask', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ system: systemPrompt, question })
});
```

Deploy the proxy on any Node host (Render, Railway, Fly.io, Vercel, etc.) and add rate limiting before making it public.

---

## 🗣️ Supported Languages

| Language | Native name | Voice locale |
|---|---|---|
| English | English | `en-IN` |
| Hindi | हिंदी | `hi-IN` |
| Telugu | తెలుగు | `te-IN` |
| Tamil | தமிழ் | `ta-IN` |
| Marathi | मराठी | `mr-IN` |
| Kannada | ಕನ್ನಡ | `kn-IN` |
| Gujarati | ગુજરાતી | `gu-IN` |
| Punjabi | ਪੰਜਾਬੀ | `pa-IN` |

> Speech recognition and synthesis quality depends on the browser and the voices installed on the user's device. Some regional-language voices may need to be installed in the OS settings.

---

## 📂 Project Structure

```
.
├── farmer_assistant.html   # Complete app: UI, styles and logic in one file
└── README.md
```

### Key functions in `farmer_assistant.html`

| Function | Purpose |
|---|---|
| `selectLang()` | Sets the response language and voice locale |
| `setQuick()` | Fills the input with a pre-translated quick question |
| `setupRecognition()` / `toggleVoice()` | Configure and control speech-to-text |
| `speakText()` | Reads an answer aloud with text-to-speech |
| `sendQuestion()` | Builds the system prompt and calls the Claude API |
| `renderChats()` | Renders the conversation history |
| `clearChat()` | Resets the conversation |

---

## 🛠️ Customization

- **Add a language:** add a button in `#langGrid` with `data-lang` and `data-voice`, add its name to `LANG_NAMES`, and add translations to each entry in `QUICK_QUESTIONS`.
- **Add a quick topic:** add a new key to `QUICK_QUESTIONS` with all language variants, plus a matching `.quick-btn`.
- **Change AI behavior:** edit the `systemPrompt` string in `sendQuestion()`.
- **Change the model or length:** edit `model` and `max_tokens` in the API request.
- **Re-theme:** adjust the CSS variables in `:root` (`--leaf`, `--sun`, `--soil`, and so on).

---

## ⚠️ Limitations & Disclaimer

- **Not a replacement for experts.** Answers are AI-generated and may contain errors. Always verify pesticide and fertilizer doses with your local Krishi Vigyan Kendra (KVK), agriculture officer or a certified agronomist before applying them.
- **No live data.** The assistant has no real-time connection to markets, weather services or government portals. "Market prices" answers are general guidance, not live mandi rates. Check [e-NAM](https://enam.gov.in/) or your local APMC for current prices.
- **No conversation memory.** Each question is sent independently; earlier messages are shown in the UI but are not passed to the AI as context.
- **Browser support.** Voice input works best in Chrome and Edge, and Firefox does not support speech recognition. It needs a network connection and microphone permission.
- **Text only.** Image-based crop disease diagnosis is not currently supported.

---

## 🗺️ Roadmap

- [ ] Backend proxy template included in the repo
- [ ] Conversation memory (multi-turn context)
- [ ] Photo upload for crop disease detection
- [ ] Live mandi prices via the Agmarknet / e-NAM data
- [ ] Weather forecast integration by location
- [ ] Offline-friendly PWA and installable app
- [ ] More languages (Bengali, Odia, Malayalam, Assamese)

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

Translation improvements from native speakers are especially appreciated.

---

## 📞 Helpful Resources

- **Kisan Call Center:** 1800-180-1551 (toll-free)
- [PM-KISAN](https://pmkisan.gov.in/)
- [PMFBY Crop Insurance](https://pmfby.gov.in/)
- [Soil Health Card](https://soilhealth.dac.gov.in/)
- [e-NAM](https://enam.gov.in/)

---



## License

No license has been added to this project yet.

---

## 👤 Author

**Dikshitha Kadakanchi**

GitHub: [@kadakanchi-dikshitha](https://github.com/kadakanchi-dikshitha)

---

<p align="center">Made with ❤️ for Indian farmers 🇮🇳</p>
