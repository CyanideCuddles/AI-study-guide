# A level solver

A one-file study helper that runs on old phones (built for iOS 12 Safari). It uses the Gemini API.

## Features
- Type a question or send a photo, then ask follow-ups
- Subject and answer style (step by step, quick, hints, teach me)
- Theme colour, text size, light and dark mode
- Copy button and the last 20 answers saved on your device

## Setup
1. Upload `index.html` and `README.md` to a public repository.
2. Settings → Pages → Deploy from a branch → `main`.
3. Open the link, then paste your key from aistudio.google.com.

**Never commit your API key.** It is stored only in your browser.

## Customise
In `index.html`: colours are at the top of `<style>`, models are in `MODELS`, and subjects are in the `subject` list.

AI answers can be wrong, so check them.
