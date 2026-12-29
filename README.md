# 🍕 Eden's Crust Pizza — Restaurant Management System (RMS)

A desktop **point-of-sale and restaurant management system** built for Eden's Crust Pizza. It runs on the shop counter computer, works with a local database, and can also serve a web dashboard for the owner.

## ✨ Features

- 🧾 Order taking, billing and receipt printing for dine-in and takeaway
- 🍕 Menu and product management with prices
- 📦 Stock and inventory tracking
- 📊 Sales reports and daily summaries
- 🖥️ Windows desktop app (installable `.exe`) plus a local server mode
- ☁️ Supabase schema included for cloud sync/backup setups

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Desktop shell | Electron |
| Database | SQLite (better-sqlite3) |
| Backend | Node.js local server |
| Cloud (optional) | Supabase (PostgreSQL) |
| Packaging | electron-builder (Windows NSIS installer) |

## 🚀 Run Locally

```bash
npm install
npm start        # desktop app
npm run server   # local web server mode
npm run dist     # build the Windows installer
```


---

Built by **[Muhammad Mudassir](https://github.com/mudassirafzal00381)** — Full Stack Developer · [Portfolio](https://mudassirafzal00381.github.io/muhammadmudassir/) · [LinkedIn](https://www.linkedin.com/in/muhammad-mudassir-336b9b410/)
