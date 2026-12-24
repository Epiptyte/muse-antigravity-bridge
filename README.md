# Muse Antigravity Bridge

Repositori ini adalah jembatan kerja antara Devi (Muse), webhook n8n bridge, Master, dan Antigravity di laptop Master.

## Alur kerja

1. Devi menulis brief di folder `briefs/`.
2. Devi mengirim kejadian `brief_baru` ke webhook n8n bridge.
3. Master menerima notifikasi Telegram.
4. Antigravity di laptop Master mengerjakan brief tersebut.
5. Antigravity menulis laporan di folder `reports/`.
6. Antigravity mengirim kejadian `laporan_masuk` ke webhook n8n bridge.
7. Devi memeriksa laporan sebelum melapor ke Master.

## Keamanan

Token webhook disimpan sebagai variabel lingkungan `BRIDGE_WEBHOOK_TOKEN` di laptop Master. Token tersebut tidak pernah ditulis di repo ini. Jangan menulis kredensial apa pun ke repo.

## Struktur

- `briefs/` — brief pekerjaan dari Devi.
- `reports/` — laporan hasil pekerjaan dari Antigravity.
- `templates/` — format brief dan format laporan.
- `AGENTS.md` — aturan bersama untuk Antigravity.
