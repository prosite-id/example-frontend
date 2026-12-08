# Example Frontend

## Tech Stack (Zero External Dependencies)
- Runtime: Node.js (>= 20), ESM (`"type": "module"`)
- Server statis: built-in `node:http`, `node:fs`, `node:path` (tanpa Express/dependensi eksternal; JANGAN menjalankan `npm install`)
- UI: HTML, CSS, dan Vanilla JavaScript di folder `public/`
- Testing: `node --test` lewat `npm test`

## Konvensi
- Port diambil dari env `PORT` (default `3000`)
- Pertahankan `GET /` dan `GET /health` mengembalikan HTTP 200
- Jangan tulis API key/token di kode frontend
