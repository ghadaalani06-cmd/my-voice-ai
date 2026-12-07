# Voice Studio

A lightweight personal voiceover workspace.

## Current prototype
- Responsive voiceover dashboard.
- Upload an audio reference or record a sample in the browser.
- Preview scripts using speech voices installed on the current device.
- Adjust preview speed and choose an available system voice.

## Important: cloning is not enabled yet
The browser preview uses the device's built-in speech synthesis. It does **not** clone the uploaded voice sample. The sample stays in the current browser page and is not sent to a server.

To enable real voice cloning and generated audio, connect a voice AI provider through a server-side API route, configure its API key as a server environment variable, and add secure sample storage. Never put provider API keys in browser JavaScript or commit them to GitHub.

## Run locally
Open `index.html` in a browser, or serve this folder with any static web server. Microphone recording requires a secure context (localhost or HTTPS).

## Responsible use
Only clone or synthesize voices you own or have explicit permission to use.
