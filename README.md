# Vaultix

Multi-user cloud file storage server built with FastAPI and SQLAlchemy, featuring server-wide SHA-256 content-addressed deduplication, version rollback, in-browser code and image editors, expiring share links, full-text search, and a token-authenticated REST API.

## Architecture

```text
    Client Layer                    Application Layer                      Storage Layer
  +-----------------+          +--------------------------+          +--------------------+
  | Browser UI      |  HTTP    | FastAPI ASGI Server      |          | SQLite / Postgres  |
  | (HTML/CSS/JS)   +--------->| (Uvicorn)                +--------->| (SQLAlchemy ORM)   |
  | Landing / Auth  |          | Starlette Signed Cookies |          +--------------------+
  | Dashboard       |          | 42 Route Handlers        |
  | Admin Console   |          | Auth / RBAC Guards       |          +--------------------+
  | Public Share    |          | SHA-256 Deduplication    +--------->| Content-Addressed  |
  +-----------------+          | Async Upload Lock        |          | Storage            |
                               | Rate Limiting            |          | uploads/<sha256>   |
  +-----------------+          | Bcrypt Password Hashing  |          +--------------------+
  | REST API        |  HTTP    | Path Traversal Guards    |
  | (curl / SDK)    +--------->| Quota Enforcement        |
  | X-API-Key Auth  |          +--------------------------+
  +-----------------+
```

### Deduplication & Garbage Collection
- Uploaded files are hashed with SHA-256 and stored at `uploads/<sha256_hash>`. Identical files uploaded by any user reference the existing physical blob without duplicating disk usage while preserving per-user ownership and access control.
- Deletions remove database records and only unlink `uploads/<sha256_hash>` when remaining references across `user_files` and `file_versions` reach zero.

## Capabilities

- **Content-Addressed Storage**: Server-wide SHA-256 deduplication with reference-counted garbage collection and per-user quota tracking.
- **In-Browser Editors**: Monospace code editor with live Markdown preview (`.py`, `.js`, `.ts`, `.json`, `.csv`, `.txt`, `.html`, `.css`, `.yaml`, `.xml`, `.sql`, `.sh`, `.log`, `.md`; 2 MB load / 5 MB save cap) and an HTML5 Canvas image editor (rotate, flip, brightness, contrast, grayscale).
- **Revision History & Rollback**: Every edit or API update creates a `FileVersion` record with one-click rollback.
- **Sharing & Collaboration**: UUID public links with optional bcrypt passcodes, expiration timers (1h, 24h, 7d, 30d), and max download limits; internal user-to-user sharing and per-file comments.
- **Full-Text Search**: Line-level content search across text files up to 1 MB.
- **Virtual Folders & Trash**: Nested virtual folders with path traversal sanitization (`normalize_folder_path()`), ZIP folder export, soft-delete trash, and remote HTTP/HTTPS URL import (5 MB limit).
- **Admin Console**: Physical disk vs. logical usage metrics, deduplication ratios, per-user quota management, and account lifecycle controls. The first registered user (or `admin`) receives admin privileges.

## Technology Stack

- **Backend**: Python 3.12, FastAPI 0.115, Uvicorn 0.30, SQLAlchemy 2.0, Jinja2 3.1, bcrypt 4.2, passlib 1.7, python-multipart
- **Database**: SQLite (development) / PostgreSQL (production)
- **Frontend**: Vanilla HTML5, CSS3, JavaScript, Lucide SVG icons

## Setup & Running

Prerequisites: Python 3.10+, pip, Git.

```bash
git clone https://github.com/Dhyanesh2603/vaultix.git
cd vaultix

# Create and activate virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000` and register an account (the first user receives admin privileges).

### Configuration

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SECRET_KEY` | `dev-secret-key-change-in-production` | Session cookie signing secret (set a strong value in production) |
| `DATABASE_URL` | `sqlite:///vaultix.db` | SQLAlchemy database URI (SQLite or PostgreSQL) |

Application constants in `main.py`: `UPLOAD_FOLDER="uploads"`, `DEFAULT_QUOTA_BYTES=10 MB`, `MAX_SINGLE_FILE_BYTES=5 MB`, `SESSION_TIMEOUT_SECONDS=1800`, `USERNAME_RE=^[a-zA-Z0-9_\-]{3,30}$`.

### Production Deployment

```bash
export SECRET_KEY="your-production-secret-key"
export DATABASE_URL="postgresql://user:pass@host:5432/vaultix"
uvicorn main:app --host 0.0.0.0 --port 10000
```

`start.sh` and `runtime.txt` (`python-3.12.3`) are included for Render/PaaS deployments.

## Database Schema

Six SQLAlchemy tables (auto-migrated on startup):
- `users`: `id`, `username`, `hashed_password`, `is_admin`, `custom_quota_bytes`, `api_key`, `totp_secret`, `totp_enabled`
- `user_files`: `id`, `filename`, `filepath`, `filehash`, `username`, `is_reference`, `size`, `upload_date`, `folder`, `is_public`, `share_token`, `share_password`, `share_expires_at`, `share_max_downloads`, `download_count`, `is_starred`, `tags`, `is_trashed`, `trashed_at`, `version`
- `file_versions`: `id`, `file_id`, `version_number`, `filename`, `filepath`, `filehash`, `size`, `created_at`, `username`
- `activity_logs`: `id`, `username`, `action`, `details`, `timestamp`, `ip_address`
- `file_comments`: `id`, `file_id`, `username`, `comment_text`, `created_at`
- `shared_files`: `id`, `file_id`, `shared_with`, `shared_by`

## API Reference

Authenticate programmatic requests with `X-API-Key: vno_live_<token>` or `Authorization: Bearer vno_live_<token>` (generated via `POST /api/keys/generate` from an authenticated session).

```bash
curl -X POST "https://your-domain.com/api/v1/upload" \
  -H "X-API-Key: vno_live_your_token_here" \
  -F "folder=/projects/reports/" \
  -F "file=@./quarterly_report.pdf"
```

Key endpoints:
- `POST /api/keys/generate` — Issue a Personal Access Token (session auth)
- `POST /api/v1/upload` — Multipart file upload with deduplication (`file`, optional `folder`)
- `POST /api/remote_upload` — Import a file from a public URL (`{"url", "folder"}`)
- `GET /api/file/content/{file_id}` / `POST /api/file/save_content/{file_id}` — Read/save text content (creates a new version)
- `GET /api/file/preview/{file_id}` — Preview metadata
- `GET /api/file/versions/{file_id}` / `POST /api/file/rollback/{version_id}` — List versions and rollback
- `GET /api/search/content?q={query}` — Full-text content search
- `POST /api/file/toggle_star/{file_id}` / `POST /api/file/update_tags/{file_id}` — Star and tag management
- `GET /api/file/comments/{file_id}` / `POST /api/file/comments/{file_id}` — File comments
- `GET /api/file/duplicate-locations/{file_id}` — List folder paths containing identical copies

## Project Structure

```text
vaultix/
├── main.py             # FastAPI routes, SQLAlchemy models, deduplication & auth logic
├── requirements.txt    # Python dependencies
├── runtime.txt         # Python version (3.12.3)
├── start.sh            # Production startup script
├── static/             # CSS, JS, and SVG icons
├── templates/          # Jinja2 templates (landing, login, signup, dashboard, admin, public_share)
└── uploads/            # Content-addressed file storage (uploads/<sha256_hash>)
```

## Security

- Passwords hashed with bcrypt; sessions use Starlette signed cookies with a 30-minute inactivity timeout.
- Folder paths sanitized via `normalize_folder_path()`; filenames stripped of control and path characters.
- Async locks guard quota checks and disk writes; uploads enforce a 0.5-second per-user cooldown.

## License

MIT.
