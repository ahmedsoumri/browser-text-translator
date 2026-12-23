# Browser Text Translator

A lightweight translation interface built with HTML, CSS and vanilla JavaScript. It lets users choose a source and target language, request a translation through the MyMemory API and interact with the translated text.

## Features
- Source and target language selection from a bundled language list.
- Text translation via the MyMemory API.
- Text-to-speech using the browser Speech Synthesis API.
- Copy source or translated text to the clipboard.

## Project structure
- `index.html` — translation interface.
- `countries.js` — language-code mapping.
- `script.js` — translation requests, speech and clipboard events.
- `style.css` — visual layout.

## Run locally
Open `index.html` in a modern browser or serve the root using a local static server. An internet connection is needed for translation. There are no package installation steps.

## Limitations
Translation is handled by a third-party service; do not submit confidential text. API quotas, browser compatibility and available speech voices may vary. This historical learning project has not been re-tested against the current service.
