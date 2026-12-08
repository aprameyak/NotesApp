# NotesApp

A note-taking app that stores everything in the browser.

## Overview

NotesApp lets you create, view and delete notes with an optional image. Notes and images are saved in the browser with IndexedDB, so there is no account and no backend. Notes stay in the browser they were created in and do not sync between devices.

## Features

- Create, read and delete notes with a name, description and optional image
- Images stored with the note in the browser
- Notes persist across refreshes and restarts
- Responsive layout in light and dark mode

## Tech Stack

- **Language:** JavaScript
- **Framework:** React
- **Database:** IndexedDB
- **Tools:** Vite, Wrangler (Cloudflare static assets)

## Architecture

A client-only React app. `src/App.jsx` renders the UI and `src/notes.js` wraps IndexedDB for storage.

## Getting Started

### Prerequisites

- Node.js and npm

### Installation

```sh
git clone https://github.com/aprameyak/NotesApp.git
cd NotesApp
npm install
```

### Usage

```sh
npm run dev
```

Live site: https://notesapp.aprameyakannan.com

## License

MIT. See [LICENSE](LICENSE).
