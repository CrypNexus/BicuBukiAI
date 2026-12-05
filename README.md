# BicuBuki AI

**Made by Biscuit Production**

A first browser-based preview of BicuBuki AI.

## Run it
Open `index.html` in a browser, or enable GitHub Pages:
1. Open the repository Settings.
2. Go to Pages.
3. Choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.

## Connect Gemini
Open **Settings** inside the app and add a Google Gemini API key. The preview sends chat requests directly from the browser.

**Important:** this is a prototype connection, not production-grade key security. The key is stored in the current browser's local storage and can be viewed by someone with access to that browser. Do not use a sensitive or paid key on a shared device. Before public launch, move AI requests to a secure backend and store provider keys as server-side environment variables.

## Current preview features
- Responsive chat interface
- Gemini-powered text chat (user-supplied API key)
- Four response personalities
- Local browser chat history
- Basic settings and model selection

Memory sync, accounts, voice, image/video tools, subscriptions, admin controls, and secure multi-user storage are not implemented yet. They should be added with a backend and appropriate provider integrations.

## Brand
BicuBuki AI — by Biscuit Production.
