# LINEAGE

**Evidence-first investigation and takedown preparation for deepfake and non-consensual intimate imagery (NCII) incidents.**

[![LINEAGE CI](https://github.com/sadaf355/Lineage/actions/workflows/ci.yml/badge.svg)](https://github.com/sadaf355/Lineage/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![Node 20](https://img.shields.io/badge/node-20-green)

## What is LINEAGE

LINEAGE is a full-stack investigation workspace designed for victims, survivor-support advocates, legal responders, and trust-and-safety teams dealing with synthetic identity abuse and non-consensual intimate imagery (NCII). It enables authorized users to document an incident, store submitted media encrypted at rest, record cryptographic hashes and upload-time metadata snapshots, trace public re-uploads, and assemble signed evidence bundles and draft legal submissions. Every automated analysis result is presented as an investigative signal with stated caveats rather than a verdict or proof.

## The problem it addresses

When manipulated or non-consensual imagery spreads across websites and messaging platforms, intermediaries routinely strip EXIF/XMP metadata, re-encode media, or delete posts before records can be preserved. Ad-hoc screenshots lack cryptographic continuity, while raw AI detection probabilities are frequently overstated as conclusive proof. LINEAGE preserves raw evidence bytes, initial metadata state, and an auditable custody sequence from first ingest while keeping an investigator in control of all external decisions.

## Key features

- **Evidence & integrity**: Streams uploads into encrypted storage with SHA-256 hashing, records immutable upload-time metadata snapshots, appends events to a per-case hash chain, and exports Ed25519-signed ZIP bundles verifiable offline (`scripts/verify_manifest.py`).
- **Analysis**: Computes 64-bit perceptual hashes (aHash, pHash, dHash), runs optional Hugging Face deepfake classification (falling back explicitly to a labelled pixel heuristic) and FaceNet embeddings, checks C2PA Content Credentials presence, and flags metadata inconsistencies.
- **Spread tracing**: Traces user-submitted public URLs to match re-uploaded images via perceptual hashes and optional ORB + RANSAC feature matching, builds an attribution-gap summary and propagation graph (in-memory or Neo4j), and maps investigator-verified or EXIF-derived locations.
- **Legal & takedown**: Generates working draft PDFs across four configurable packs—Platform Preservation Request (`preservation`), India IT Rules Notice (`it_rules`: 2 h high-risk complaint, 3 h order, 36 h individual complaint), US TAKE IT DOWN Act Request (`tida`: 48 h), and NCRP Complaint Summary (`ncrp`)—plus a BSA Section 63 certificate draft gated on counsel review status.
- **Security & privacy**: Encrypts stored uploads with Fernet, encrypts TOTP MFA secrets with single-use recovery codes, scans uploads via streaming EICAR/pixel/ClamAV checks (`off`, `log`, or `enforce`), retains deletion tombstones, and supports configurable case retention.
- **Safety & responsible use**: Blurs sensitive media previews by default, provides a Quick Exit control, offers a bilingual English/Hindi `/responsible-use` guide, enforces PII redaction before optional external LLM prose calls, and never dispatches takedowns automatically.

## How it works

```mermaid
flowchart LR
    U["1. Upload media"] --> S["2. Sniff, limits & malware scan"]
    S --> E["3. Fernet encrypted storage + SHA-256"]
    E --> M["4. Upload-time metadata snapshot"]
    M --> A["5. Hashing, detection & forensics"]
    A --> C["6. Per-case hash-chained audit log"]
    C --> B["7. Ed25519 manifest & signed ZIP bundle"]
```

**Incident walkthrough (from case creation to verifiable bundle):**

1. **Register and authenticate**: A user registers an account (`POST /auth/register`), logs in with short-lived JWT access tokens and rotated refresh cookies, optionally enrols TOTP MFA, and creates an incident workspace.
2. **Upload and preserve media**: Submitted images, videos, or audio files pass magic-byte sniffing, pixel/decompression-ratio/frame/duration limit checks, and streaming malware/EICAR scanning before encrypted storage and SHA-256 recording.
3. **Snapshot and analyze**: LINEAGE saves an immutable upload-time metadata snapshot, runs forensic consistency checks on images (EXIF/XMP/IPTC/ICC), computes perceptual hashes, and runs optional deepfake/face-embedding models.
4. **Trace and map spread**: The investigator logs known sightings or submits a public URL for bounded hash/ORB matching, then manually accepts or rejects candidate matches before updating the propagation graph.
5. **Review gaps and draft submissions**: Rule-based checks generate an Attribution Gap analysis, chronological timeline, case report PDF, and draft legal/takedown PDFs stamped with the deployment's `LEGAL_REVIEW_STATUS`.
6. **Sign and export**: Signing creates an Ed25519 manifest (`manifest.json`) anchored to the case audit chain head hash; bundle export packages indexes, `hashes.sha256`, `custody_log.json`, `verify_manifest.py`, and optional encrypted-at-rest source media into one ZIP.

## Architecture

| Component | Technology | Role |
|---|---|---|
| Backend API | FastAPI (Python 3.12) | 20 router modules (102 paths / 117 operations), auth, upload guard, forensics, bundles |
| ORM & migrations | SQLAlchemy + Alembic | 12 model modules and 7 migration revisions (up to `e81a4b2c9d10`) |
| Frontend SPA | React 18, Vite 5, TypeScript, Tailwind | 16 screens covering upload, locker, lineage map/graph, reports, automation, settings |
| Primary database | SQLite (dev) / PostgreSQL 16 (prod) | Case, media, snapshot, audit chain, manifest, and tombstone persistence |
| Background worker | Redis 7 + Python worker (`app.worker`) | Optional async job queue, scheduled retention purge, and abandoned-capture sweep |
| Malware scanner | Built-in stream guard + optional ClamAV | Sniffing, EICAR detection, decompression/video bounds, and optional `clamd` integration |
| Graph store | In-memory KnowledgeGraph / optional Neo4j | Investigation graph view derived from SQL records with automatic in-memory fallback |

```text
.
├── backend/
│   ├── alembic/             Database migration environment and 7 schema revisions
│   ├── app/
│   │   ├── core/            Settings, security headers, password hashing, PyJWT auth
│   │   ├── models/          SQLAlchemy models (incidents, media, sources, audit, tombstones)
│   │   ├── routers/         20 FastAPI router modules (102 paths / 117 API operations)
│   │   └── services/        Encryption, hashing, metadata forensics, bundles, legal packs, ML
│   ├── eval/                Detector evaluation harness and leakage checks
│   └── tests/               Pytest test suite (unit, API, migration, hygiene, Neo4j integration)
├── frontend/
│   ├── src/screens/         16 React views including Landing, Locker, Lineage, Report, ResponsibleUse
│   └── tests/e2e/           Playwright E2E and @axe-core/playwright accessibility specs
├── deploy/                  Production Docker Compose, Caddyfile, clamd.conf, .env.production.example
├── docs/                    Threat model, integrity specs, forensics notes, model card, runbooks
├── scripts/                 Dependency audit, offline manifest verifier, SBOM, backup/restore tools
├── blender/                 Standalone Blender script for rendering the 3D scene asset
├── .github/workflows/       CI pipeline and security/SBOM workflows
├── DEPLOY.md                Deployment notes and operational caveats
└── docker-compose.demo.yml  HTTP-only local multi-container demo Compose template
```

## Evidence integrity model

- **Per-case hash chain**: Every audited action writes a SHA-256 `event_hash` linking canonical event fields (`incident_id`, `seq`, `actor_user_id`, `actor_email`, `action`, `target_type`, `target_id`, `details_json`, `created_at`) to `prev_hash` (`seq` 1..N, enforced unique per incident). Chain verification detects modified, inserted, or missing rows inside a case log.
- **Signed manifests & anchors**: An Ed25519 signing key signs the canonical JSON manifest of evidence SHA-256 digests and embeds `audit_anchor` (the audit chain head sequence and hash). Exporting a bundle copies `audit_anchor` into `bundle_index.json`, `custody_log.json`, and `manifest.json` for offline comparison against an externally stored head hash (`scripts/verify_manifest.py`).
- **Signed case bundle contents** (when exported via `GET /incidents/{id}/evidence/bundle`):
  - `README_VERIFY.txt` — step-by-step third-party verification instructions.
  - `manifest.json` — latest Ed25519-signed manifest envelope (if generated).
  - `hashes.sha256` & `evidence_index.csv` — `sha256sum -c`-compatible checksums and recorded timestamps.
  - `bundle_index.json` & `custody_log.json` — full archive index, `audit_anchor`, and exported hash-chain events.
  - `verify_manifest.py` — standalone offline verifier script.
  - `files/` — original media files, included **only** when the caller explicitly passes `include_files=true`.
- **Metadata snapshot comparison (`POST /incidents/{id}/media/{mid}/metadata/compare`)**: Compares a later copy against the upload-time snapshot and classifies the state as:
  - `unchanged` — comparable metadata fields match the preserved snapshot.
  - `changed against snapshot` — shared metadata fields differ in value from the preserved snapshot.
  - `stripped` — metadata present in the preserved snapshot is absent in the compared copy.
  - `inconsistent` — some earlier fields are absent (when stripping cannot be distinguished from parser coverage).
  - `unknown` — no preserved snapshot exists or no comparable fields are shared.
- **What it does NOT prove**: Integrity records confirm that stored bytes and logs have not been silently altered after upload. They do **not** prove who created or originally posted the media, whether depicted events occurred, a creator's IP address, or legal admissibility by themselves.

## Security and privacy

- **At-rest encryption**: Uploaded media and page captures are encrypted on disk (or optional S3-compatible storage) using Fernet (`FILE_ENCRYPTION_KEY`), with key rotation via `FILE_ENCRYPTION_KEY_PREVIOUS`. Temporary decrypted inspection files are cleaned on exit and server startup.
- **Authentication & MFA**: Uses HS256 JWT access tokens (`PyJWT`), single-use rotated refresh tokens stored hashed in SQL with `X-Lineage-CSRF` protection, and TOTP MFA (`MFA_ENCRYPTION_KEY`) with single-use recovery codes.
- **Upload defenses**: Magic-byte sniffing (`UPLOAD_SNIFF_MODE`), pixel/decompression-ratio/frame/duration limits enforced before heavy decoding, and streaming EICAR/ClamAV scanning (`MALWARE_SCAN_MODE`: `off`, `log`, or `enforce`).
- **Case tombstones & retention**: Deleting an incident records a `CaseTombstone` containing the final audit head hash and deletes encrypted files. Optional `RETENTION_PURGE_ENABLED` purges expired cases after `DATA_RETENTION_DAYS`, and `CAPTURE_SWEEP_ENABLED` cleans unaccepted page captures after `CAPTURE_SWEEP_GRACE_MINUTES` (floored at 60 minutes).
- **Documentation**: See [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md), [docs/EVIDENCE_INTEGRITY.md](docs/EVIDENCE_INTEGRITY.md), [docs/METADATA_FORENSICS.md](docs/METADATA_FORENSICS.md), and runbooks for [Incident Response](docs/runbooks/INCIDENT_RESPONSE.md), [Key Compromise](docs/runbooks/KEY_COMPROMISE.md), [Backup & Restore](docs/runbooks/BACKUP_RESTORE.md), and [DPIA Template](docs/runbooks/DPIA_TEMPLATE.md).

## Quick start (local dev)

**Prerequisites**: Python `3.12` (tested on `3.12.10`), Node `20.x` or compatible LTS, and `npm`.

### 1. Start the backend API

*Linux / macOS:*

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
uvicorn app.main:app --port 8000
```

*Windows (PowerShell):*

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
alembic upgrade head
uvicorn app.main:app --port 8000
```

Confirm startup: `GET http://127.0.0.1:8000/health` returns HTTP `200` with `"status":"ok"`.
Install test and audit dependencies with `pip install -r requirements-dev.txt`. Optional heavy ML models are specified in [backend/requirements-ml.txt](backend/requirements-ml.txt), and optional C2PA cryptographic validation in [backend/requirements-c2pa.txt](backend/requirements-c2pa.txt).

### 2. Start the frontend

In a second terminal:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

*(On PowerShell, use `Copy-Item .env.example .env`.)* Open `http://localhost:5173`, select **Get Started** (or visit `/login`), and register your first user account in the UI.

### 3. Run tests and audits locally

```bash
# Backend suite (from backend/ with .venv active)
pytest -q -p no:cacheprovider

# Frontend typecheck, unit tests, and production build (from frontend/)
npx tsc --noEmit
npm run test
npm run build

# Frontend end-to-end & accessibility suite (from frontend/)
# On a fresh Linux machine, run `npx playwright install --with-deps chromium` first.
npm run test:e2e

# Python dependency vulnerability check (from repo root with pip-audit==2.10.1 installed)
python scripts/audit_python.py
```

## Configuration

Full templates live in [backend/.env.example](backend/.env.example), [frontend/.env.example](frontend/.env.example), and [deploy/.env.production.example](deploy/.env.production.example). Never commit `.env` files.

| Variable | Purpose | Default | Required in production |
|---|---|---|---|
| `ENV` | Runtime mode (`development` / `production`) | `development` | Yes (`production`) |
| `DATABASE_URL` | SQLAlchemy DSN | `sqlite:///./data/lineage.db` | Yes (PostgreSQL) |
| `JWT_SECRET_KEY` | HS256 JWT signing secret | `dev-only-secret-change-me` | **Yes** |
| `FILE_ENCRYPTION_KEY` | Fernet key for stored uploads | `""` (dev key auto-created) | **Yes** |
| `MANIFEST_SIGNING_KEY` | Ed25519 seed/PEM for manifests | `""` (dev key auto-created) | **Yes** |
| `MFA_ENCRYPTION_KEY` | Fernet key for TOTP secrets | `""` | **Yes** (if MFA enabled) |
| `MFA_REQUIRED` | Block non-auth routes until MFA enrolled | `false` | Recommended (`true`) |
| `AUTH_COOKIE_SECURE` | Mark refresh cookies `Secure` | `false` | **Yes** (`true`) |
| `CORS_ORIGINS` | Allowed frontend origin list | `http://localhost:5173,...` | **Yes** |
| `MALWARE_SCAN_MODE` | Upload scanner (`off`/`log`/`enforce`) | `log` | Recommended (`enforce`) |
| `UPLOAD_SNIFF_MODE` | Byte-level sniffing (`off`/`log`/`enforce`) | `enforce` | Recommended (`enforce`) |
| `MAX_UPLOAD_MB` | Maximum accepted upload size (MB) | `500` | Configured |
| `LEGAL_REVIEW_STATUS` | Counsel review gate (`pending`/`approved`) | `pending` | Advisory (`pending` until reviewed) |
| `PRELOAD_MODELS` | Load ML models at startup | `true` (`false` in `.env.example`) | Optional |
| `REDIS_URL` | Redis broker for worker & rate limits | `""` | Yes if worker enabled |
| `DATA_RETENTION_DAYS` | Retention window before purge (if enabled) | `30` | Optional |
| `HOSTING_RDAP_ENABLED` | Query public RDAP for traced domains/IPs | `false` | No (off by default) |
| `NEO4J_URI` | Optional Neo4j Bolt URI | `""` (in-memory fallback) | No |
| `ANTHROPIC_API_KEY` | Optional Claude API key for prose/Copilot | `""` (deterministic fallback) | No |
| `GEMINI_API_KEY` | Optional Gemini search-phrase helper | `""` | No |
| `ADMIN_EMAILS` | Allow-list for `/admin/operations/summary` | `""` | Optional |
| `VITE_API_URL` | Frontend API base URL (`frontend/.env`) | `http://localhost:8000` | **Yes** |

## Production deployment

[deploy/docker-compose.prod.yml](deploy/docker-compose.prod.yml) defines a multi-container stack: Caddy (`80`/`443` HTTPS reverse proxy), PostgreSQL 16, Redis 7, ClamAV, FastAPI (`api`), Python background worker (`worker`), and the static Vite frontend (`web`). Only Caddy publishes external ports; Postgres, Redis, and ClamAV remain on the internal Docker network. See [DEPLOY.md](DEPLOY.md) for deployment architecture notes.

Checklist before going live:
1. Copy `deploy/.env.production.example` to `deploy/.env` and generate unique high-entropy values for `POSTGRES_PASSWORD`, `JWT_SECRET_KEY`, `FILE_ENCRYPTION_KEY`, `MANIFEST_SIGNING_KEY`, and `MFA_ENCRYPTION_KEY`.
2. Set `DOMAIN` so `app.<domain>` and `api.<domain>` resolve under the same parent domain (required for same-site refresh cookies).
3. Keep `MFA_REQUIRED=true` and ensure `LEGAL_REVIEW_STATUS` reflects real counsel sign-off (see [docs/LEGAL_REVIEW.md](docs/LEGAL_REVIEW.md)).
4. Back up the PostgreSQL volume, `lineage_data` volume, and `FILE_ENCRYPTION_KEY` together (see [docs/runbooks/BACKUP_RESTORE.md](docs/runbooks/BACKUP_RESTORE.md)); losing `FILE_ENCRYPTION_KEY` renders encrypted evidence unreadable.
5. Validate the Compose syntax (`docker compose -f deploy/docker-compose.prod.yml config -q` with required env vars set). Note: the ClamAV production Compose stack has **not yet been verified end-to-end** against live traffic in this repository's build environment.

## Testing and CI

GitHub Actions workflows live in [.github/workflows/ci.yml](.github/workflows/ci.yml) and [.github/workflows/security.yml](.github/workflows/security.yml):

| Job | Checks run | Latest measured local result |
|---|---|---|
| `backend` | `compileall` on `app eval prefetch_models.py`, `pytest --cov=app --cov-fail-under=70` | **478 passed, 9 skipped** (0 failed); `compileall` exit `0` |
| `dependency-audit` | `python scripts/audit_python.py` (`pip-audit`), `npm audit --omit=dev --audit-level=high --package-lock-only` | `pip-audit: ok`; `found 0 vulnerabilities` |
| `frontend` | `npm run test` (Vitest), `npm run build` (`tsc -b && vite build`), Playwright + `@axe-core/playwright` E2E/a11y | **13 passed** (Vitest); **24 passed** (Playwright, 0 serious axe issues) |
| `docker-config` | `docker compose config` validation on [backend/docker-compose.yml](backend/docker-compose.yml) & [docker-compose.demo.yml](docker-compose.demo.yml), `bash -n scripts/demo.sh` | Config checks validated (`exit 0`) |
| `security.yml` | CodeQL (Python + JS/TS), Gitleaks secret scan, CycloneDX SBOM generation (`scripts/make_sbom.py`) | Configured in GitHub Actions |

Additional operational guides: [docs/RUN_FIRST.md](docs/RUN_FIRST.md) and [docs/DEMO_RUNBOOK.md](docs/DEMO_RUNBOOK.md).

## Status and limitations

- **Detector accuracy is unmeasured**: `backend/eval/images/` ships empty; no precision/recall evaluation has been run on a labelled dataset yet (see [docs/DETECTOR_MODEL_CARD.md](docs/DETECTOR_MODEL_CARD.md)). Without `requirements-ml.txt`, detection uses the explicitly labelled pixel-heuristic fallback.
- **Legal packs require counsel review**: `LEGAL_REVIEW_STATUS` defaults to `pending`. Configurable statutory deadlines (India IT Rules 2 h / 3 h / 36 h tracks, US TAKE IT DOWN Act 48 h, NCRP) are planning aids requiring counsel confirmation and are not legal advice.
- **RFC 3161 timestamps**: `MANIFEST_TSA_URL` is blank by default and has not been tested against a live Time-Stamp Authority; in-process parsing checks imprint, nonce, and time without validating the TSA CMS signature or certificate chain (verify via OpenSSL, see [docs/EVIDENCE_INTEGRITY.md](docs/EVIDENCE_INTEGRITY.md)).
- **Optional external integrations**: When `ANTHROPIC_API_KEY` or `GEMINI_API_KEY` is blank, report summaries and Copilot use deterministic grounded output and search-phrase generation is disabled; PII redaction (`PROMPT_REDACT_PII=true`) runs before optional external prose calls, and Gemini search phrases require explicit per-image consent.
- **Hindi PDF font availability**: [report_pdf.py](backend/app/services/report_pdf.py) checks for system Devanagari fonts (`NotoSansDevanagari-Regular.ttf` or `Lohit-Devanagari.ttf`) and falls back to `Helvetica` when absent, which does not render Devanagari glyphs.
- **CI environment coverage**: The 9 skipped backend tests cover live Neo4j integration (skipped when `NEO4J_TEST_URI` is unset) and the PostgreSQL parallel-writer sequence test (`test_audit_db.py`, skipped without `TEST_POSTGRES_URL`). Full Docker + ClamAV Compose orchestration is not run in CI.
- **Static & optional components**: The `Roadmap` UI screen contains static product copy; RDAP hosting enrichment, C2PA signature verification (`requirements-c2pa.txt`), and headless browser tracing are disabled or optional by default.

## Responsible use

LINEAGE is built strictly for victim support, defensive evidence preservation, and authorized incident response. The application includes a bilingual English/Hindi [ResponsibleUse](frontend/src/screens/ResponsibleUse.tsx) page at `/responsible-use` setting explicit boundaries:

- Only upload media you are authorized to preserve or investigate.
- Do not use LINEAGE to target, harass, or surveil individuals, or to perform non-consensual identity searches.
- Do not treat detection scores, metadata checks, or draft legal packs as legal advice or conclusive proof. In India, urgent cybercrime complaints can be filed through [cybercrime.gov.in](https://www.cybercrime.gov.in/).

## Contributing, security reporting, and license

- **Contributing**:
  1. Run the backend test suite (`pytest -q -p no:cacheprovider`) and dependency audit (`python scripts/audit_python.py`).
  2. Run the frontend checks (`npx tsc --noEmit`, `npm run test`, `npm run build`, and `npm run test:e2e`).
  3. Confirm no `.env` files, keys, or test media are staged in `git status`.
- **Security reporting**: No `SECURITY.md` file is currently present in this repository. Until one is added, please avoid posting suspected vulnerabilities in public issues and contact the repository maintainer privately via GitHub.
- **License**: No `LICENSE` file is currently present in this repository; copyright and licensing terms are not yet specified.
