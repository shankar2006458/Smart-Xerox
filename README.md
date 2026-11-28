# Smart Xerox

A simple, single-file web app for uploading documents and getting a print queue number — no backend, no sign-up, no install.

Just open the HTML file and start printing.

---

## What it does

1. **Upload** your documents (PDF, DOC, DOCX, JPG, PNG).
2. **Preview** pages before printing.
3. **Customize** print settings — colour, paper size, copies, orientation, sides, page range.
4. **Pick payment** — Cash at counter or UPI (scan QR).
5. **Get a queue number** — show it at the counter and collect your prints.

---

## Features

- 📄 **Multiple file support** — PDF, DOC, DOCX, JPG, JPEG, PNG
- 👁️ **In-app preview** — zoom, page thumbnails, page-by-page navigation
- ⚙️ **Full print control** — colour/B&W, A4/A3/Letter, copies, duplex, page ranges
- 🧾 **Live price summary** — auto-calculated before checkout
- 💳 **Cash & UPI payment** — UPI shows a scannable QR code
- 🎫 **Queue ticket** — generated instantly after order is placed
- 📦 **My Orders & History** — track active and past orders
- 👤 **Profile** — name and phone stored in your browser only
- 🔒 **Local-only** — all files stay on your device (IndexedDB)
- 📱 **Works on mobile and desktop**

---

## How to use

1. Download `index.html`.
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Upload a file and follow the steps.

No server. No build. No dependencies to install.

---

## Tech stack

| Piece | Purpose |
|-------|---------|
| Vanilla HTML / CSS / JS | App shell and logic |
| [PDF.js](https://mozilla.github.io/pdf.js/) | PDF rendering & preview |
| [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) | DOCX preview |
| [JSZip](https://stuk.github.io/jszip/) | Required by docx-preview |
| [Lucide](https://lucide.dev/) | Icons |
| IndexedDB | Local file & order storage |

All libraries are loaded from CDN — nothing to install.

---

## Browser support

Works in any browser that supports IndexedDB and modern ES2017+:

- Chrome 80+
- Edge 80+
- Firefox 75+
- Safari 14+

---

## Privacy

- Files never leave your device.
- Orders and profile are stored **locally** in your browser.
- Clearing browser data will remove saved files, orders, and profile.

---

## Admin access

Tap the **Smart Xerox logo 3 times quickly** to open the admin page in a new tab.


---

## Developer

**Shankar Prasad Pyke**

---

## License

Free to use and modify for personal or internal use.
