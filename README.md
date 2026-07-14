# Animal Shelter — Adoption Interest Queue

A responsive, accessible vanilla HTML/CSS/JavaScript queue manager for adoption-interest requests. It recreates the supplied corporate-dashboard direction without external libraries or network dependencies.

## Features

- Add, view, edit, delete and undo deletion of queue requests
- Client-side validation, duplicate-phone detection, sanitization and draft autosave
- Persistent queue, UI filters, sort choice and theme in LocalStorage
- Live search, priority/status filters, five sorting modes and pagination
- Animated statistics, canvas priority chart, responsive navigation and dark mode
- JSON backup/restore, CSV export and print support
- Keyboard shortcuts: `Ctrl+F` search, `Ctrl+N` new request, `Ctrl+D` theme, `Esc` close dialog
- Offline banner and disabled mutation controls while offline

## Folder Structure

```text
project/
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── images/
│   └── icons/
└── README.md
```

## Run

Open `index.html` in any modern browser. A local server is optional but recommended for development, for example `python -m http.server` from this folder.

## Screenshots

The implementation follows the supplied Adoption Interest Queue reference: a crisp blue-and-white dashboard, summary cards, intake form, queue table, and prioritization panel.

## Future Improvements

Connect the storage layer to a secured backend API; add authenticated staff roles, server-side data validation, and a dedicated PDF generation service.
