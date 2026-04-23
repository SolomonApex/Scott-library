# 📚 Scott's Library

A private, offline-first personal library tracker for Scott's 300+ book collection.

**Live URL:** https://solomonapex.github.io/scott-library/

---

## Features

- **ISBN Lookup** — Type or scan an ISBN barcode; book details auto-fill from Open Library (free, no API key)
- **Full book tracking:** title, author, publisher, year, cover image, shelf location, category, condition, status, borrowed-by, notes
- **Library grid** — Visual book cards with cover images, status badges, category tags
- **Search** by title or author
- **Filter** by category or status (In Library / Borrowed Out)
- **Sort** by title, author, or date added
- **Stats bar** — Total books, borrowed out count, categories count
- **CSV Export** — Back up your entire library
- **CSV Import** — Restore from backup
- **100% offline** — All data stored in browser localStorage, no server needed

## Tech Stack

- Pure HTML + CSS + JavaScript (no frameworks)
- localStorage for data persistence
- Open Library API for ISBN lookups (free, no key required)
- Mobile-first, responsive design

## Usage

### Adding a Book
1. Tap **+ Add Book**
2. Type or scan the ISBN from the back of the book
3. Tap **Look Up** — title, author, publisher, year, and cover fill automatically
4. Add shelf location, category, condition
5. Tap **Save Book**

### Manual Entry
If ISBN lookup fails, just fill in the fields manually.

### Tracking Borrowed Books
Set Status to **Borrowed Out** and enter the borrower's name.

### Backup & Restore
- **⬇ CSV** — Downloads all books as a spreadsheet
- **⬆ Import** — Restore from a previous CSV backup

## GitHub Pages Setup

To enable the live URL, Jeff needs to:
1. Go to https://github.com/SolomonApex/scott-library
2. Click **Settings** → **Pages**
3. Under "Source," select **Deploy from a branch**
4. Select branch: **main**, folder: **/ (root)**
5. Click **Save**

The app will be live at: https://solomonapex.github.io/scott-library/

---

*Built by Solomon Apex for Scott — April 2026*
