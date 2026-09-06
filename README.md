<p align="center">
  <strong>VinnoDrive</strong>
</p>

<p align="center">
  A high-performance, multi-tenant cloud storage platform with content-addressed deduplication, in-browser editors, and developer APIs.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12">
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy 2.0">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License MIT">
</p>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Database Schema](#database-schema)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Author](#author)

---

## Overview

VinnoDrive is a production-grade cloud storage platform engineered for performance, security, and developer extensibility. Built on FastAPI and SQLAlchemy, it features server-wide SHA-256 content-addressed deduplication that ensures each unique file is stored exactly once on disk regardless of how many users upload it, while maintaining strict per-user ownership boundaries and privacy guarantees.

The platform provides a complete file management experience including in-browser code editing with Markdown preview, an interactive image canvas studio, revision history with one-click rollback, granular public link sharing with passcode protection and expiration controls, full-text content search, and a RESTful developer API with Personal Access Token authentication.

---

## Key Features

### Content-Addressed Global Deduplication

VinnoDrive implements a server-wide SHA-256 deduplication engine. Every uploaded file is hashed and stored under `uploads/<sha256_hash>`. When any user uploads a file whose hash already exists on disk, no additional storage is consumed. This architecture delivers significant storage savings at scale while preserving complete per-user file ownership, quota billing, and access control.

- Physical files are stored exactly once across the entire server
- Individual user privacy and ownership boundaries are strictly preserved
- Zero-quota penalties for duplicate re-uploads within a user's account
- Reference-counted garbage collection ensures physical files are removed only when no database records reference them

### In-Browser Code and Markdown Editor

Edit source code and documentation files directly in the browser without downloading. Supported file types include `.py`, `.js`, `.ts`, `.json`, `.csv`, `.txt`, `.html`, `.css`, `.yaml`, `.xml`, `.sql`, `.sh`, `.log`, and `.md`.

- Monospace code editor with syntax-aware formatting
- Real-time split-view Markdown preview renderer for `.md` files
- Automatic incremental version creation on every save (v1, v2, v3...)
- File content capped at 2 MB for editor loading, 5 MB for saves

### Interactive Image Canvas Studio

An in-browser image editing suite for quick visual adjustments without external tools.

- 90-degree rotation and horizontal flip transformations
- Real-time brightness, contrast, and grayscale filter sliders
- Canvas-rendered preview with instant versioned save back to the drive
- Base64 data URI encoding for lossless round-trip editing

### Revision History and Rollback

Every file maintains a complete, immutable revision history. Each save operation (code editor, image studio, or API update) creates a new `FileVersion` record preserving the previous state.

- Full version timeline with timestamps, file sizes, and hash identifiers
- One-click rollback restores any file to any previous historical state
- Version records are preserved even when the current file is modified
- Rollback operations are logged in the activity timeline

### Protected and Expiring Share Links

Share files externally with granular security controls that go beyond simple public URLs.

- Generate unique UUID-based public share tokens
- Optional bcrypt-hashed passcode protection for sensitive files
- Configurable link expiration timers (1 hour, 24 hours, 7 days, 30 days)
- Maximum download count limits that automatically invalidate links
- Direct user-to-user sharing within the platform for internal collaboration

### Full-Text Content Search

Search within the actual contents of text-based files across the entire drive.

- Searches across `.txt`, `.md`, `.py`, `.js`, `.html`, `.css`, `.json`, `.csv`, `.sql`, `.yaml`, `.yml`, `.xml`, `.log`, and `.sh` files
- Returns matching line numbers with contextual snippet previews
- Scans files up to 1 MB in size for performance optimization

### Developer REST API

Programmatic file management via authenticated REST endpoints.

- Generate Personal Access Tokens (`vno_live_<hex>`) from the dashboard
- Upload files via `POST /api/v1/upload` with `X-API-Key` or `Authorization: Bearer` headers
- Full multipart form data support with optional folder targeting
- JSON responses with file metadata, deduplication status, and error details

### Remote URL Cloud Importer

Import files directly from any publicly accessible URL into the drive.

- HTTP/HTTPS URL fetching with configurable User-Agent headers
- Automatic filename extraction from URL paths and Content-Disposition headers
- Size validation (5 MB limit) and SHA-256 deduplication on imported content
- Direct folder targeting for organized imports

### Trash and Recycle Bin

Two-stage deletion prevents accidental data loss and provides a recovery safety net.

- Soft-delete moves files to Trash without consuming active storage quota
- One-click restoration returns files to their original folder locations
- Bulk empty trash permanently purges all trashed items with disk cleanup
- Individual permanent deletion with cascading cleanup of versions, comments, and shares

### Virtual Folder Management

Organize files in a hierarchical directory structure with full CRUD operations.

- Create nested virtual folders at any depth
- Path traversal protection via `normalize_folder_path()` sanitization
- Download entire folder hierarchies as compressed ZIP archives
- Delete folders with cascading removal of all contained files

### File Collaboration

Built-in discussion threads and sharing capabilities for team workflows.

- Per-file comment threads with timestamped author attribution
- User-to-user file sharing with access control enforcement
- Shared With Me and Shared By Me views on the dashboard
- Activity logging for all collaboration events

### Storage Analytics and Monitoring

Comprehensive storage metrics and usage breakdowns for users and administrators.

- Real-time storage usage progress bar with quota percentage
- Category-based breakdown (Images, Documents, Videos, Audio, Code, Archives, Other)
- Space saved through deduplication displayed prominently
- Top 5 largest files listing for quick storage management

### Administrator Console

A dedicated management dashboard for platform administrators.

- Global physical disk consumption metrics across all users
- Server-wide deduplication efficiency ratios and space savings
- Per-user file counts, storage usage, and quota management
- Granular per-user quota adjustment (in MB)
- Account lifecycle management with cascading data cleanup
- First registered user or user `admin` automatically receives admin privileges

### Dark and Light Theme

Native theme support with persistent preference storage.

- CSS custom property-based theming for instant switching
- System preference detection via `prefers-color-scheme` media query
- Pre-render theme application in `<head>` to prevent flash of unstyled content
- Theme toggle button available on every page throughout the application

---

## Architecture

```
                                          VinnoDrive Architecture
 
    Client Layer                    Application Layer                      Storage Layer
  +-----------------+          +--------------------------+          +--------------------+
  |                 |          |                          |          |                    |
  |  Browser UI     |  HTTP    |  FastAPI ASGI Server     |          |  SQLite / Postgres |
  |  (HTML/CSS/JS)  +---------> (Uvicorn)                +---------->  (SQLAlchemy ORM)  |
  |                 |          |                          |          |                    |
  |  Landing Page   |          |  Session Middleware      |          +--------------------+
  |  Login / Signup |          |  (Starlette Signed       |
  |  Dashboard      |          |   Cookie Sessions)       |          +--------------------+
  |  Admin Console  |          |                          |          |                    |
  |  Public Share   |          |  42 Route Handlers       |          |  Content-Addressed |
  |                 |          |  Auth / RBAC Guards      +---------->  File Storage      |
  +-----------------+          |  SHA-256 Deduplication   |          |  uploads/<hash>    |
                               |  Async Upload Lock       |          |                    |
  +-----------------+          |  Rate Limiting           |          +--------------------+
  |                 |          |                          |
  |  REST API       |  HTTP    |  Bcrypt Password Hashing |
  |  (curl / SDK)   +---------> Path Traversal Guards     |
  |  X-API-Key Auth |          |  Quota Enforcement       |
  |                 |          |                          |
  +-----------------+          +--------------------------+
```

### Deduplication Flow

```
  Upload Request
       |
       v
  Calculate SHA-256 Hash
       |
       v
  File exists at uploads/<hash>?
      / \
    Yes   No
     |     |
     |     v
     |   Write file to uploads/<hash>
     |     |
     v     v
  Create UserFile DB record
  (is_reference = 1 if dup, 0 if new)
       |
       v
  Create FileVersion v1 record
       |
       v
  Return success response
```

### Garbage Collection Flow

```
  Delete / Empty Trash / Remove User
       |
       v
  Remove UserFile DB record
       |
       v
  Count remaining references
  (UserFile + FileVersion records for this hash)
       |
       v
  References == 0?
      / \
    Yes   No
     |     |
     v     |
  os.remove(uploads/<hash>)
     |     |
     v     v
  Operation complete
```

---

## Technology Stack

| Layer | Technology | Purpose |
|:------|:-----------|:--------|
| **Runtime** | Python 3.12 | Core application runtime |
| **Framework** | FastAPI 0.115 | Asynchronous ASGI web framework with automatic request validation |
| **Server** | Uvicorn 0.30 | High-performance ASGI server with hot reload support |
| **ORM** | SQLAlchemy 2.0 | Database toolkit with declarative model definitions |
| **Database** | SQLite (dev) / PostgreSQL (prod) | Persistent storage with automatic schema migration |
| **Templates** | Jinja2 3.1 | Server-side HTML template rendering |
| **Security** | bcrypt 4.2 + passlib 1.7 | Password hashing with configurable salt rounds |
| **File Handling** | python-multipart 0.0.9 | Multipart form data parsing for file uploads |
| **Frontend** | Vanilla HTML5 / CSS3 / JavaScript | Zero-framework UI with native Web APIs |
| **Design System** | Executive Minimalist | Plus Jakarta Sans + JetBrains Mono typography, Sage Teal accent palette |
| **Icons** | Lucide SVG | Standardized 18px inline SVG icon system |

---

## Getting Started

### Prerequisites

- Python 3.10 or higher
- pip (Python package manager)
- Git

### Installation

**1. Clone the repository:**

```bash
git clone https://github.com/Dhyanesh2603/vinnodrive.git
cd vinnodrive
```

**2. Create and activate a virtual environment:**

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux / macOS
python3 -m venv venv
source venv/bin/activate
```

**3. Install dependencies:**

```bash
pip install -r requirements.txt
```

**4. Launch the development server:**

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

**5. Open your browser:**

```
http://127.0.0.1:8000
```

**6. Create your account:**

Navigate to the signup page and register. The first user account automatically receives administrator privileges.

---

## Configuration

VinnoDrive is configured via environment variables with sensible defaults for local development.

| Variable | Default | Description |
|:---------|:--------|:------------|
| `SECRET_KEY` | `dev-secret-key-change-in-production` | Cryptographic secret for session cookie signing. **Must be changed in production.** |
| `DATABASE_URL` | `sqlite:///vinnodrive.db` | Database connection URI. Supports SQLite and PostgreSQL. |

### Application Constants

These values are defined in `main.py` and can be modified as needed:

| Constant | Value | Description |
|:---------|:------|:------------|
| `UPLOAD_FOLDER` | `uploads` | Directory for content-addressed physical file storage |
| `DEFAULT_QUOTA_BYTES` | 10 MB | Default per-user storage quota |
| `MAX_SINGLE_FILE_BYTES` | 5 MB | Maximum size for a single uploaded file |
| `SESSION_TIMEOUT_SECONDS` | 1800 (30 min) | Inactivity timeout before session invalidation |
| `USERNAME_RE` | `^[a-zA-Z0-9_\-]{3,30}$` | Username validation pattern (3-30 alphanumeric characters) |

---

## Database Schema

VinnoDrive uses 6 database tables managed through SQLAlchemy ORM with automatic schema migration on startup.

### Users (`users`)

| Column | Type | Description |
|:-------|:-----|:------------|
| `id` | Integer, PK | Auto-incrementing primary key |
| `username` | String, Unique, Indexed | User's login identifier |
| `hashed_password` | String | bcrypt-hashed password |
| `is_admin` | Integer (0/1) | Administrative privilege flag |
| `custom_quota_bytes` | Integer | Per-user storage quota in bytes (default: 10 MB) |
| `api_key` | String, Unique, Nullable | Personal Access Token for API authentication |
| `totp_secret` | String, Nullable | Reserved for 2FA TOTP integration |
| `totp_enabled` | Integer (0/1) | Reserved for 2FA status |

### User Files (`user_files`)

| Column | Type | Description |
|:-------|:-----|:------------|
| `id` | Integer, PK | Auto-incrementing primary key |
| `filename` | String, Indexed | Sanitized display name |
| `filepath` | String | Path to physical file in `uploads/` |
| `filehash` | String, Indexed | SHA-256 content hash |
| `username` | String, Indexed | Owner's username |
| `is_reference` | Integer (0/1) | 1 = deduplicated copy (0 bytes quota charge) |
| `size` | Float | File size in bytes |
| `upload_date` | DateTime | Upload timestamp (UTC) |
| `folder` | String, Indexed | Virtual folder path (e.g., `/documents/`) |
| `is_public` | Integer (0/1) | Public share link enabled |
| `share_token` | String, Unique, Nullable | UUID public share token |
| `share_password` | String, Nullable | bcrypt-hashed share passcode |
| `share_expires_at` | DateTime, Nullable | Share link expiration timestamp |
| `share_max_downloads` | Integer, Nullable | Maximum allowed downloads |
| `download_count` | Integer | Cumulative download counter |
| `is_starred` | Integer (0/1), Indexed | Favorite/pinned flag |
| `tags` | String | Comma-separated tag labels |
| `is_trashed` | Integer (0/1), Indexed | Soft-delete trash flag |
| `trashed_at` | DateTime, Nullable | Trash timestamp |
| `version` | Integer | Current revision number |

### File Versions (`file_versions`)

| Column | Type | Description |
|:-------|:-----|:------------|
| `id` | Integer, PK | Auto-incrementing primary key |
| `file_id` | Integer, Indexed | Reference to parent `UserFile.id` |
| `version_number` | Integer | Revision counter (1, 2, 3...) |
| `filename` | String | Filename at time of revision |
| `filepath` | String | Path to versioned physical file |
| `filehash` | String | SHA-256 hash of this version |
| `size` | Float | Version file size in bytes |
| `created_at` | DateTime | Version creation timestamp (UTC) |
| `username` | String, Indexed | File owner |

### Activity Logs (`activity_logs`)

| Column | Type | Description |
|:-------|:-----|:------------|
| `id` | Integer, PK | Auto-incrementing primary key |
| `username` | String, Indexed | Acting user |
| `action` | String | Action category (upload, trash, restore, delete, share, edit, login, etc.) |
| `details` | String | Human-readable action description |
| `timestamp` | DateTime | Action timestamp (UTC) |
| `ip_address` | String, Nullable | Client IP address |

### File Comments (`file_comments`)

| Column | Type | Description |
|:-------|:-----|:------------|
| `id` | Integer, PK | Auto-incrementing primary key |
| `file_id` | Integer, Indexed | Target file reference |
| `username` | String, Indexed | Comment author |
| `comment_text` | String | Comment body |
| `created_at` | DateTime | Comment timestamp (UTC) |

### Shared Files (`shared_files`)

| Column | Type | Description |
|:-------|:-----|:------------|
| `id` | Integer, PK | Auto-incrementing primary key |
| `file_id` | Integer, Indexed | Shared file reference |
| `shared_with` | String, Indexed | Recipient username |
| `shared_by` | String, Indexed | Granting username |

---

## API Reference

### Authentication

All API endpoints require authentication via Personal Access Token. Generate a token from the Dashboard settings panel.

**Header format:**
```
X-API-Key: vno_live_<your_token>
```
or
```
Authorization: Bearer vno_live_<your_token>
```

---

### Generate API Key

```
POST /api/keys/generate
```

Requires active browser session. Returns a new Personal Access Token.

**Response:**
```json
{
  "api_key": "vno_live_a1b2c3d4e5f6..."
}
```

---

### Upload File

```
POST /api/v1/upload
```

Upload a file programmatically with automatic deduplication.

**Request:**
```bash
curl -X POST "https://your-domain.com/api/v1/upload" \
  -H "X-API-Key: vno_live_your_token_here" \
  -F "folder=/projects/reports/" \
  -F "file=@./quarterly_report.pdf"
```

**Parameters:**

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `file` | File | Yes | The file to upload (max 5 MB) |
| `folder` | String | No | Target folder path (default: `/`) |

**Response (201 Created):**
```json
{
  "success": true,
  "file_id": 42,
  "filename": "quarterly_report.pdf",
  "size": 1048576,
  "folder": "/projects/reports/",
  "is_duplicate": false
}
```

**Error Responses:**

| Status | Description |
|:-------|:------------|
| 400 | File exceeds 5 MB limit or storage quota exceeded |
| 401 | Invalid or missing API key |
| 422 | Missing required `file` field |

---

### Remote URL Import

```
POST /api/remote_upload
```

Import a file from a public URL. Requires active browser session.

**Request (JSON body):**
```json
{
  "url": "https://example.com/dataset.csv",
  "folder": "/imports/"
}
```

**Response:**
```json
{
  "success": true,
  "filename": "dataset.csv",
  "message": "Uploaded successfully"
}
```

---

### File Content (Read)

```
GET /api/file/content/{file_id}
```

Retrieve text content for in-browser editing. Files must be under 2 MB.

---

### File Content (Save)

```
POST /api/file/save_content/{file_id}
```

Save updated text content. Creates a new version automatically.

**Request (JSON body):**
```json
{
  "content": "updated file content here..."
}
```

---

### File Preview

```
GET /api/file/preview/{file_id}
```

Get preview metadata for a file (type detection, download URL, size).

---

### Version History

```
GET /api/file/versions/{file_id}
```

Returns all revisions for a file.

**Response:**
```json
{
  "versions": [
    {
      "id": 5,
      "version_number": 2,
      "filename": "script.py",
      "size": 2048,
      "created_at": "Aug 15, 14:30",
      "is_current": true
    },
    {
      "id": 3,
      "version_number": 1,
      "filename": "script.py",
      "size": 1024,
      "created_at": "Aug 14, 09:15",
      "is_current": false
    }
  ]
}
```

---

### Rollback Version

```
POST /api/file/rollback/{version_id}
```

Restore a file to a previous version state.

---

### Content Search

```
GET /api/search/content?q={query}
```

Full-text search within file contents across text-based files.

**Response:**
```json
{
  "results": [
    {
      "file_id": 12,
      "filename": "config.yaml",
      "folder": "/settings/",
      "matches": [
        {"line": 15, "text": "database_url: postgresql://..."}
      ]
    }
  ]
}
```

---

### Toggle Star

```
POST /api/file/toggle_star/{file_id}
```

Toggle the starred/favorite status of a file.

---

### Update Tags

```
POST /api/file/update_tags/{file_id}
```

Update tags for a file.

**Request (JSON body):**
```json
{
  "tags": "report, Q3, finance"
}
```

---

### Comments

```
GET  /api/file/comments/{file_id}    # List comments
POST /api/file/comments/{file_id}    # Add comment
```

**Add Comment Request (JSON body):**
```json
{
  "comment": "Looks good, approved for release."
}
```

---

### Duplicate Locations

```
GET /api/file/duplicate-locations/{file_id}
```

Returns all folder paths where identical copies of this file exist.

---

## Project Structure

```
vinnodrive/
|
|-- main.py                         # Core application (FastAPI routes, models, business logic)
|-- requirements.txt                # Python dependencies
|-- runtime.txt                     # Python version declaration (3.12.3)
|-- start.sh                        # Production startup script
|-- .gitignore                      # Git exclusion rules
|
|-- static/
|   |-- style.css                   # Executive Minimalist Design System
|   |-- script.js                   # Supplementary client scripts
|   +-- icons/                      # SVG icon assets
|
|-- templates/
|   |-- landing.html                # Public landing page with feature showcase
|   |-- login.html                  # Authentication sign-in form
|   |-- signup.html                 # User registration form
|   |-- dashboard.html              # Main drive workspace (file management, editors, modals)
|   |-- admin.html                  # Administrator console (metrics, quota management)
|   |-- public_share.html           # Public share link access and passcode verification
|   +-- index.html                  # Legacy compatibility page
|
|-- uploads/                        # Content-addressed file storage (uploads/<sha256_hash>)
|-- vinnodrive.db                   # SQLite database (auto-created on first run)
+-- venv/                           # Python virtual environment (not tracked)
```

---

## Deployment

### Production with Uvicorn

```bash
export SECRET_KEY="your-production-secret-key"
export DATABASE_URL="postgresql://user:pass@host:5432/vinnodrive"
uvicorn main:app --host 0.0.0.0 --port 10000
```

### Render / Cloud Deployment

The project includes `start.sh` and `runtime.txt` for seamless deployment on platforms like Render:

**`start.sh`:**
```bash
uvicorn main:app --host 0.0.0.0 --port 10000
```

**`runtime.txt`:**
```
python-3.12.3
```

### Environment Variables for Production

| Variable | Required | Description |
|:---------|:---------|:------------|
| `SECRET_KEY` | **Yes** | Strong random string for session security |
| `DATABASE_URL` | Recommended | PostgreSQL connection URI for production persistence |

---

## Security Considerations

- **Password Storage**: All passwords are hashed using bcrypt with automatic salt generation
- **Session Management**: Signed cookie sessions with 30-minute inactivity timeout
- **Path Traversal Protection**: All folder paths are sanitized through `normalize_folder_path()` to prevent directory traversal attacks
- **Filename Sanitization**: Uploaded filenames are stripped of control characters and illegal path characters
- **Concurrency Safety**: Async locks protect quota calculations and disk operations from race conditions
- **Rate Limiting**: Upload endpoints enforce a 0.5-second cooldown per user to prevent abuse

---

## License

This project is licensed under the MIT License.

---

## Author

**Dhyanesh S** - [GitHub](https://github.com/Dhyanesh2603)
