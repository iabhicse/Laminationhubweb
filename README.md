# Lamination Hub — PHP & MySQL Edition

Full **PHP + MySQL** conversion of the **Lamination Hub** personalized gifts storefront, 3D/AR preview studio, bill designer, customer portal, analytics dashboard, and admin backend (replacing Firebase RTDB & Firebase Auth).

## Project Structure

- `index.php` — Main storefront & admin dashboard shell with PHP bootstrap
- `assets/js/app.js` — Frontend logic wired to PHP + MySQL REST APIs (with offline `localStorage` read fallback)
- `assets/css/style.css` — Base stylesheet
- `config/database.php` — PDO MySQL connection & automatic database/table initializer
- `database/schema.sql` — Normalized MySQL schema (15 tables, `utf8mb4_unicode_ci`)
- `includes/bootstrap.php` — PHP sessions, JSON helpers, admin & customer auth guards
- `includes/StoreRepository.php` — Transactional PDO repository for all store entities
- `api/auth.php` — Admin login/logout/password update, customer email register/login, mobile login, and profile sync (wishlist, addresses, occasion reminders)
- `api/store.php` — Storefront load/save, 10s live version sync, order submission, order tracking, review submission, and visitor lead registration/lookup
- `api/analytics.php` — Pageview tracking, daily/source/city/device aggregates, and real-time visitor presence heartbeat
- `api/media.php` — 3D `.glb`/`.gltf` model uploads, image uploads, bill template save/reset, and Google Drive CORS proxy + metadata inspector
- `api/backup.php` — Admin-authenticated full JSON backup export/restore and leads CSV export
- `.htaccess` — Protects `config/`, `database/`, and `includes/` from direct HTTP access and maps clean `/api/...` routes
- `uploads/` — Local storage for uploaded `.glb` models, images, and Drive proxy cache

## Setup Instructions (XAMPP / WAMP / Laragon / Apache)

1. **Copy the folder** `LaminationHub-php` into your web server document root (e.g. `C:\xampp\htdocs\laminationhub\`).
2. **Start Apache and MySQL** in XAMPP / WAMP / Laragon.
3. **Configure database credentials** (if needed) in `config/database.php` or via environment variables:
   - `DB_HOST` (default `127.0.0.1`)
   - `DB_PORT` (default `3306`)
   - `DB_NAME` (default `lamination_hub`)
   - `DB_USER` (default `root`)
   - `DB_PASS` (default `""`)
4. **Automatic Database Setup:**
   - Simply open `http://localhost/laminationhub/` in your browser — `config/database.php` automatically creates the `lamination_hub` database, all 15 tables, and seeds default products, categories, banners, coupons, and reviews on first run.
   - Or manually import `database/schema.sql` via phpMyAdmin / MySQL CLI.
5. **Admin Panel Login:**
   - Default Admin Password: `admin123`
   - Change it immediately under **Admin Panel → Settings → Security & Access → Admin Password**.

## Notes on 3D Models & Google Drive Links

- Uploading `.glb` / `.gltf` files in Admin saves them directly to `uploads/models/` and registers them in the `glb_models` MySQL table.
- Google Drive image and 3D `.glb` links are proxied and cached locally via `api/media.php?action=drive_proxy` and `api/media.php?action=drive_meta`.
