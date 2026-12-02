# Fridge Chef 🥬

A responsive vegetarian recipe idea generator. Enter ingredients and get three dish ideas with prep/cook times, ingredients on hand, extras, and steps.

## Run locally
Open `index.html` in a browser. No build step required.

## AI mode (optional)
Open **Connect AI** and paste your own OpenAI API key. The key is held in the current browser tab's `sessionStorage` and requests go directly from your browser to the OpenAI API using `gpt-4.1-mini`. API usage may incur charges. Do not use this on shared devices. For a public multi-user production app, put AI calls behind a server-side function and never expose a shared API key in frontend code.

Without a key, the app still provides built-in vegetarian recipe suggestions.

## Publish with GitHub Pages
1. In this repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Wait for the Pages deployment to finish. Your site will be at:
   `https://vinifredn.github.io/fridge-chef/`

## Features
- Vegetarian-only recipe suggestions (no meat, fish, or seafood)
- Three dishes per request
- Preparation, cooking and total time
- Ingredients you have, extras needed, and step-by-step instructions
- Surprise Me mode
- Responsive layout for mobile and desktop
