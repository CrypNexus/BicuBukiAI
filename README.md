# BicuBukiAiLab

**Made by Biscuit Production**

BicuBukiAiLab is a browser-based AI bot creator and in-app agent prototype.

## Features
- Built-in **BicuBuki Creator** bot: describe the bot you want and Gemini can create it.
- Create System, Coder, Social, and General bots from chat.
- Open newly created bots using the in-chat **Open Bot** button.
- Browse, search, edit, chat with, and delete bots.
- Separate conversation history for each bot.
- In-app agent actions: rename/update/delete bots (delete asks for confirmation), list bots, navigate pages, and change theme.
- System bots can enable browser speech-to-text voice input in bot chats (browser support and microphone permission required).
- Social bots can create text-only post drafts, which appear in **Post drafts** and can be copied or deleted.
- Google Gemini API connection in Settings.
- Responsive dark interface with a light theme option.

## Run it
Open `index.html` in a browser, or enable GitHub Pages:
1. Open repository **Settings**.
2. Go to **Pages**.
3. Choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.

## Gemini setup
1. Create an API key in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Open BicuBukiAiLab and go to **Settings**.
3. Paste the key, choose an available Gemini model, and save.
4. Open **BicuBuki Creator** from My bots and describe the bot you want to create.

## Important prototype limitations
- Bot profiles, drafts, and conversations are saved in the current browser's local storage; they do not sync across devices or users.
- The API key is stored in browser local storage and sent directly from the browser to Google's Gemini API. Anyone with access to that browser profile may be able to retrieve it. Do not use a sensitive or paid key on a shared device.
- Never commit API keys to this repository.
- This is not production-grade key security. Before public multi-user use, move provider requests to a secure backend and store secrets as server-side environment variables.
- Voice input uses the browser's speech-recognition feature; support varies by browser and language. It is speech-to-text input, not a full live voice conversation.
- Social post creation currently saves text drafts only. It does not connect Facebook/Instagram, publish posts, upload images, or schedule daily posts. Real publishing requires a Meta developer app, approved permissions, OAuth, and a secure backend.
- Coder bots can generate code in chat, but this prototype does not execute generated code.
- Gemini model availability, quotas, and pricing depend on Google's current API access and account terms.
