# ⚡️ Current.ai: Your Hyper-Intelligent Web Sidekick

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/your-repo/current-ai)
[![Platform](https://img.shields.io/badge/Platform-Chrome-orange.svg)](https://google.com/chrome)

> **Stop just browsing. Start interacting.** Current.ai is a premium, state-of-the-art Chrome extension that turns any website into an interactive AI workspace. Powered by Google's Gemini API, it doesn't just "chat" with the page—it understands, analyzes, and _acts_ on it.

---

## 🚀 The flagship Features

### 🧠 1. Agentic Browser Actions (The "Hands" of AI)

**Why it's a game changer:** Current.ai is the first extension that actually _moves_ for you.

- **Autonomous Interaction**: Type `Click the login button` or `Fill this form with dummy data` and watch the AI navigate the DOM in real-time.
- **Visual Pulse Feedback**: Every time the AI interacts with a button or link, a beautiful 3D-pulsing highlight indicates exactly where the "magic" is happening.
- **Custom DOM Scanner**: Our proprietary heuristic scanner identifies interactive elements even when they use non-standard HTML or complex shadow roots.
- **Smart Element Selection**: Found by label, ARIA-role, placeholder, or even just a text query (e.g. "The green button").

### ✨ 2. Smart Insights 2.0 (The "Nugget" Feed)

**Why it's a game changer:** No more reading 5,000-word articles to find one fact.

- **Proactive Analysis**: Click the ✨ sparkles to instantly extract a curated tray of "Nuggets".
- **Categorized Intelligence**:
  - 📘 **[FACT]**: The core dataPoints—stats, dates, and definitions.
  - 📗 **[ACTION]**: What you can _do_ next (e.g., "Register for the webinar").
  - 📙 **[IDEA]**: Creative takeaways and strategic suggestions.
- **Interactive Deep-Dives**: Click any nugget chip to instantly start a focused conversation about that specific insight.

### 🎭 3. AI Persona Gallery (The "Experts")

**Why it's a game changer:** Get an expert's perspective, not just a chatbot's response.

- **Universal Assistant**: The balanced, helpful default for general tasks.
- **Senior Developer**: Technical, concise, and architecture-focused. Perfect for debugging and code reviews.
- **ELI5 (Explain Like I'm 5)**: Turns complex jargon into simple, kid-friendly metaphors.
- **Critical Debater**: Challenges your assumptions and looks for logical fallacies and biases.
- **Creative Writer**: Transforms dry content into engaging, flowery, and vivid prose.

### 🎨 4. Design-First Aesthetics (The "Soul")

**Why it's a game changer:** It doesn't look like an extension. It looks like a premium OS tool.

- **8-Way Resizable Panel**: Grab any edge or corner to perfectly size your workspace (powered by a custom-built low-latency resizer).
- **Advanced Theme Presets**:
  - **Neon**: Cyberpunk high-glow dark mode for night owls.
  - **Nord**: Clean, matte arctic colors for ultimate focus.
  - **Paper**: Warm cream textures and serif fonts (`Georgia`) for long-form reading.
  - **Glass**: The flagship frosted-glass look with layered even more polish.
- **Dynamic Accent Colors**: Pick any hex code and watch the entire widget (buttons, icons, ripples) adapt instantly to your brand.
- **Micro-Animations**: Fluid transitions, staggered entrances, and soft shadows for a premium feel.

### 👁️ 5. Vision & Precision Cropping (The "Eyes")

**Why it's a game changer:** Show, don't just tell.

- **Targeted Capture**: Use the **Camera** tool to crop specific page regions (charts, diagrams, code blocks).
- **Embedded History**: Your screenshots are saved _inside_ the chat bubbles for seamless context.
- **Full-Res Preview**: Click any thumbnail to see a high-definition preview in a new tab.

---

## 🎙️ Command Center (Built for Speed)

Current.ai is optimized for zero-friction interaction:

1. **Hybrid Slash Commands**: Type `/` to see a wide range of powerful actions across categories (Analysis, Productivity, Creative, Education). Use commands like `/tldr`, `/tone`, `/fix`, `/mail`, `/action`, `/tweet`, `/story`, `/pros-cons`, `/quiz`, `/eli5`, or `/translate`.
2. **Highlight-to-Chat**: Select any text on a webpage, and a floating AI button appears. Click it to immediately chat about that specific selection.
3. **Word-for-Word Dictation**: Our real-time Speech-to-Text (STT) engine captures your voice live, updating the input field as you speak.
4. **Rich Export**: Export your entire chat history as a clean Markdown file with one click.
5. **Text-to-Speech (TTS)**: Let the AI read its responses back to you with a single click on the speaker icon.
6. **Custom Prompt Library**: Save your own "Magic Commands" and pin them to the welcome screen for one-click access.

---

## 🛠️ Step-by-Step setup

1. **Download**: Clone this repo or download the ZIP from the releases page.
2. **Install**:
   - Open Chrome and navigate to `chrome://extensions/`.
   - Enable **Developer Mode** (top-right toggle).
   - Click **Load Unpacked** and select the `/Current.ai` folder.
3. **API Key Generation**:
   - Visit [Google AI Studio](https://aistudio.google.com/apikey).
   - Generate a free API key.
4. **Configuration**:
   - Click the Current.ai icon on any page.
   - Go to **Settings** (gear icon) and paste your key.
   - Choose your favorite **Persona** and **Theme**.

---

## 💡 Real-World Use Cases

- **Researcher**: Summarize research papers and extract citations using the `/tldr` slash command.
- **Developer**: Use "Senior Developer" mode to explain complex pull requests or debug stack traces directly from a GitHub page.
- **Writer**: Draft high-energy social media posts based on news articles with the `/tweet` command.
- **Language Learner**: Use `/translate` to see immediate translations of foreign language blogs without leaving the page.

---

## 📼 Smart Processing

- **YouTube Transcript Support**: Open Current.ai on any YouTube video, and it automatically extracts the transcript, allowing you to "chat" with the video content without watching a second.
- **Clearing Browsing State**: Easily reset your current tab's chat and context using the clear button in the header.

---

## 🧬 Technical Architecture

- **Core**: Vanilla JS for zero-dependency performance and maximum compatibility.
- **DOM Heuristics**: Custom recursive scanner identifies interactive elements even when they use non-standard HTML or complex shadow roots.
- **Streaming**: Server-Sent Events (SSE) for low-latency character streaming.
- **Security**: Manifest V3 compliant, using `chrome.storage.local` for private data persistence.
- **Privacy**: No external trackers. Direct-to-Gemini encrypted communication.

---

## 🗺️ Roadmap (Future Scope)

- [ ] **Multi-Tab Intelligence**: Context-sharing across multiple browser tabs.
- [ ] **PDF Support**: Direct analysis of local and hosted PDF documents.
- [ ] **Magic Form Filler**: One-click profile-based form completion across any site.
- [ ] **Custom Style Presets**: An even deeper theme engine with user-defined CSS imports.

---

## 📜 Privacy & Security

Current.ai is built with a "Privacy First" philosophy. We do not store your data on any external servers. All processing is done locally or through your direct connection to the Google Gemini API.

Read our full **[Privacy Policy](PRIVACY_POLICY.md)** for more details.

---

_Current.ai — Built for those who want an AI that doesn't just talk, but acts._ ⚡️
