# Offline Chatbot & Rule Editor

A chatbot that answers from rules you can read and edit. It runs entirely in the browser: no server, no account and no AI service. The interface is in French.

**Live:** https://aymanefakihi.github.io/chatbot-offline/ · **Case study:** https://www.aymanefakihi.com/projects/offline-chatbot-rule-editor

![Offline Chatbot & Rule Editor](https://www.aymanefakihi.com/projects/offline-chatbot-rule-editor.png)

## Features

- Rules made of text patterns, possible answers and optional conditions
- Remembers a name or a pending question and uses it in later answers
- Editor to add, change, delete, import and export rules as JSON
- Rules, history and usage counts stay in your browser (localStorage)

## Files

- `app.js`: rule engine, editor and storage
- `rules.json`: the 11 starter rules
- `index.html`, `style.css`: the page

A rule looks like this:

```json
{ "id": "thanks", "patterns": ["merci", "thanks"], "responses": ["Avec plaisir !"] }
```

## Run it

There is nothing to install. Serve the folder and open http://localhost:8000:

```bash
python3 -m http.server
```
