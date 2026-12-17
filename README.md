# Praktikum 06 - Keamanan Dasar Web Service

Proyek lokal pendidikan, tidak layak dipublikasi tanpa hardening produksi.

| | |
|---|---|
| Nama | Angelia Rahmah |
| NIM | 240104040054 |
| Kelas | TI 24 B |
| Mata Kuliah | Web Service Engineering (dosen: Muhayat, M.IT) |

## Persiapan
1. Node.js 24.x, npm, OpenSSL, VS Code.
2. `npm install` (atau `npm ci` bila ada package-lock.json). Dependensi: `express@5.3.0`, `swagger-ui-express@5.0.1` (versi tetap).
3. Salin `.env.example` menjadi `.env`, lalu isi rahasia sendiri (minimal 12 karakter).
4. Buat sertifikat lokal (Command Prompt):
   `openssl req -x509 -newkey rsa:2048 -sha256 -days 7 -nodes -keyout certs/localhost.key -out certs/localhost.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"`
5. `npm run docs`, lalu `npm start`.
6. Akses `https://localhost:3443/docs` hanya setelah memasang trust sertifikat khusus lingkungan lokal, atau gunakan client yang mempercayai sertifikat lewat `NODE_EXTRA_CA_CERTS`.
7. Pengujian otomatis dari terminal kedua:
   `set NODE_EXTRA_CA_CERTS=%CD%\certs\localhost.crt` lalu `npm run testapi`.

## Endpoint
| Endpoint | Akses | Status berhasil |
|---|---|---|
| GET /health | Publik | 200 |
| POST /auth/login | API key + username/password | 200 + access_token |
| POST /auth/logout | Bearer token | 204 |
| GET /api/buku | reader atau admin | 200 |
| GET /api/buku/:id | reader atau admin | 200 |
| POST /api/buku | admin | 201 + Location |
| PUT /api/buku/:id | admin | 200 |
| DELETE /api/buku/:id | admin | 204 |

## Akun kelas
Username `admin` / `pembaca`; password dibaca dari `.env` dan tidak disimpan di kode.
Token opaque berlaku 15 menit, tersimpan di memori proses.

## Batas desain
Belum ada database, audit trail formal, secret manager, persistent sessions, penjadwalan rotasi kunci, rate limiting terdistribusi, atau PKI publik. Jangan commit `.env` dan sertifikat private key.
