# expertsoft finanzas — CRUD App (MySQL + Express + Bootstrap)

A lightweight library management application with a *REST API (Node.js + Express + MySQL)* and a *simple HTML + Bootstrap 5 UI. You can run the frontend via **VS Code Live Server (Go Live)* or optionally with *Vite* (proxying to the backend). Includes *full CRUD* for *Loans, **Users, and **Books*, plus seed scripts to populate the database.

---

## ✨ Features

* *Backend API:* Node.js + Express + mysql2 with connection pooling.
* *Frontend:* HTML + Bootstrap 5 + vanilla JavaScript (Go Live–friendly).
* *CRUD Modules:*

  * *Loans* (/prestamos)
  * *Users* (/usuarios) — DB column nombre_completo
  * *Books* (/libros) — primary key isbn
* *Seeders* for quick database population.
* *CORS* enabled and clean JSON error responses.

---

## 🧰 Tech Stack

* *Backend:* Node.js, Express, mysql2, dotenv, cors
* *Frontend:* HTML, Bootstrap 5, vanilla JS
* *Database:* MySQL 8+
* *Optional:* Vite (dev server + proxy)

---

## 📁 Project Structure


.
├─ index.html            # Loans UI
├─ usuarios.html         # Users UI
├─ libros.html           # Books UI
├─ app/
│  └─ js/
│     ├─ main.js         # Loans page logic
│     ├─ usuarios.js     # Users page logic
│     └─ libros.js       # Books page logic
├─ server/
│  ├─ index.js           # Express API
│  ├─ conexion_db.js     # MySQL pool (dotenv)
│  └─ seeders/
│     └─ run_seeders.js  # Seed data script
├─ docs/
│  └─ script_db.sql      # DB schema
├─ .env.example          # Env variables template
├─ package.json
└─ (optional) vite.config.js


---

## ✅ Prerequisites

* *Node.js LTS:* 18/20/22
* *MySQL:* 8+
* *VS Code + Live Server* (for Go Live) or *Vite*

---

## 🚀 Quick Start (Windows or Linux)

### 1) Create database schema

bash
# Windows
mysql -u YOUR_USER -p < docs\script_db.sql

# Linux / macOS
mysql -u YOUR_USER -p < docs/script_db.sql


This creates the expertsoft_finanzas DB and the tables usuarios, libros, and prestamos.

### 2) Create your .env file (based on .env.example):

env
DB_HOST=localhost
DB_PORT=3306
DB_USER=YOUR_USER
DB_PASSWORD=YOUR_PASSWORD
DB_NAME=expertsoft_finanzas


### 3) Install dependencies

bash
npm install


### 4) (Optional) Seed data

bash
node server/seeders/run_seeders.js


### 5) Start the backend

bash
node server/index.js
# → server ready at http://localhost:3000


### 6) Open the frontend

* *Go Live:* open index.html, usuarios.html, or libros.html in VS Code and click Go Live.
* *Vite (optional):* create vite.config.js with backend proxy, then run:

bash
npm run dev


---

## 🛠 Troubleshooting

* *Access denied for user 'root'@'localhost' (using password: NO):* .env not found or missing credentials. Make sure .env exists and contains valid DB info.
* *Unknown database 'biblioteca\_easy':* run docs/script_db.sql to create DB.
* *ERR\_CONNECTION\_REFUSED:* backend is not running or wrong port.
* *Port 3000 in use:* change app.listen(3000) to another port and update frontend URLs or proxy config.

---

## 📜 License

See LICENSE file for details.

---

## 🙌 Acknowledgements

* Bootstrap via CDN
* Express/mysql2 for API
* VS Code Live Server for quick previews
* 
