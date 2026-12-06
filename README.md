# BicuBukiAiLab

**Made by Biscuit Production**

BicuBukiAiLab is a browser-based AI bot creator MVP stored in the `BicuBukiAI` repository.

## Features
- Create custom bots with a name, avatar, personality, instructions, and welcome message.
- Browse, search, edit, chat with, and delete bots.
- Keep separate conversation history for each bot.
- Connect a Google Gemini API key from the in-app Settings page.
- Responsive dark interface for desktop and mobile.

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
4. Create a bot and start a chat.

## Important prototype limitations
- Bot profiles and conversations are saved in the current browser's local storage; they do not sync across devices or users.
- The API key is stored in browser local storage and sent directly from the browser to Google's Gemini API. Anyone with access to that browser profile may be able to retrieve it. Do not use a sensitive or paid key on a shared device.
- Never commit API keys to this repository.
- This is not production-grade key security. Before public multi-user use, move provider requests to a secure backend and store secrets as server-side environment variables.
- Account login, cloud sync, shared memory, voice, image tools, and multi-user administration are not implemented yet.
- Gemini model availability, quotas, and pricing depend on Google's current API access and account terms.

