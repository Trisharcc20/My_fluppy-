# 🐾 Myfluppy – Your Free AI Chatbot

Myfluppy is a beautiful, single-file AI chatbot powered by **Google Gemini API** (free). No installation, no server, no dependencies — just open the HTML file in your browser and start chatting.

---

## ✨ Features

- 🤖 Powered by **Gemini 2.0 Flash** (Google's free AI model)
- 💬 Smooth chat UI with user & bot bubbles
- ⌨️ Animated typing indicator
- 💡 Quick suggestion chips to start conversations
- 🧹 Clear chat button
- 📱 Fully responsive — works on mobile & desktop
- 🔑 API key stored locally in your browser (never sent anywhere else)
- 🌙 Dark purple theme with gradient accents

---

## 🚀 Getting Started

### Step 1 — Get a Free Gemini API Key

1. Visit **[https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)**
2. Sign in with your **Google account**
3. Click **"Create API Key"**
4. Copy the key — it looks like: `AIzaSy...`

> ✅ No credit card required. Google provides a generous free tier.

### Step 2 — Run Myfluppy

1. Download **`myfluppy.html`**
2. Double-click the file — it opens in your browser
3. Paste your Gemini API key when prompted
4. Click **"Let's go!"** and start chatting! 🎉

---

## 📁 Project Structure

```
myfluppy/
└── myfluppy.html   ← The entire app (HTML + CSS + JS in one file)
└── README.md       ← This file
```

No frameworks, no npm, no build step — it's all in one `.html` file.

---

## 🔑 API Key & Privacy

- Your API key is saved in your **browser's localStorage** under the key `myfluppy_gemini_key`
- It is **never** sent to any server other than Google's Gemini API
- To remove your key: open browser DevTools → Application → Local Storage → delete `myfluppy_gemini_key`

---

## 🛠️ Customization

You can open `myfluppy.html` in any text editor and tweak:

| What | Where in the file |
|---|---|
| Bot personality | `SYSTEM_INSTRUCTION` variable in the `<script>` tag |
| Bot name & emoji | Search for `Myfluppy` and `🐾` |
| Color theme | CSS `:root` variables at the top of `<style>` |
| Suggestion chips | The `.chip` elements in the HTML |
| AI model | `gemini-2.0-flash` in the fetch URL |

---

## 💬 Example Conversations

> **You:** Who are you?
> **Myfluppy:** Hey there! I'm Myfluppy, your friendly AI companion! 🐾 I'm here to help you with questions, creative writing, explanations, jokes — basically anything you'd like to chat about!

---

## 🌐 Browser Compatibility

| Browser | Supported |
|---|---|
| Chrome / Edge | ✅ Yes |
| Firefox | ✅ Yes |
| Safari | ✅ Yes |
| Mobile browsers | ✅ Yes |

---

## 📜 License

Free to use, modify, and share for personal projects.

---

Made with 💜 using Google Gemini API
