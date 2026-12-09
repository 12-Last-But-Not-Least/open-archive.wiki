# Open Archive Wiki

Welcome to the open-archive wiki!

Researchers sign in with a Bluesky (AT Protocol) handle, create a profile, create or join labs through invitation links, and add publications. Public lab pages collect the publications of their current members.

Live site: https://open-archive-production.up.railway.app/

> **Wiki layout.** Each `##` heading below is one wiki page. Each `###` heading is a section within that page. Sidebar order matches the table of contents.

## Contents

1. [Getting Started](#getting-started): set up and run locally
2. [Product Guide](#product-guide): what the app does and who can do what
3. [Architecture](#architecture): components and data ownership
4. [Backend Reference](#backend-reference): modules, API, security
5. [Frontend Reference](#frontend-reference): pages and scripts
6. [Testing](#testing): which suite covers what
7. [CI/CD and Deployment](#cicd-and-deployment): workflows, Railway, Pages
8. [Configuration](#configuration): environment variables
9. [Contributing](#contributing): conventions and repo rules
10. [Background](#background): user research and design docs

---

## Getting Started

### Prerequisites

Python 3.12, Node 22.

### Setup and run

```sh
pip install -r requirements.txt && npm ci
python scripts/dev.py          # builds with --with-account, serves http://127.0.0.1:8000
```

Open http://127.0.0.1:8000/account/. Locally the OAuth client uses loopback metadata, so Bluesky sign-in works against `127.0.0.1` without extra setup. Local state (SQLite, encryption key) is written to `.local/`, which is git-ignored.

### Everyday commands

| Task | Command |
|---|---|
| Build static shells into `dist/` | `python scripts/build.py` |
| Backend tests (build first) | `python -m pytest -q tests/test_backend.py tests/test_hosting.py` |
| One Python test | `python -m pytest -q tests/test_backend.py -k <name>` |
| Frontend unit tests | `npm test` |
| One JS test file | `node --test tests/account.test.js` |
| Lint (ESLint + Ruff) | `npm run lint` (also `pip install -r requirements-lint.txt`) |
| Browser screenshot scenarios | `npm run test:browser` |
| Two-account E2E | `npx playwright install chromium`, then `npm run test:mvp` |

### Repository map

| Path | Contents |
|---|---|
| `backend/` | FastAPI app and helpers (see [Backend Reference](#backend-reference)) |
| `web/` | HTML templates, `app.js` (public pages), `account.js` (account page), `style.css` |
| `scripts/` | `build.py`, `dev.py`, `deploy_backend.py`, `export_transcript.py`, visual-diff tools |
| `lexicons/publication.json` | Schema of the publication record stored in each user's PDS |
| `data/` | `site.json` and `papers.json` stubs. No researcher or lab examples are shipped |
| `tests/` | Python (`test_*.py`), JS unit (`*.test.js`), `browser/` (Playwright screenshots), `e2e/` (two-account flow), `load/` |
| `.github/` | Workflows and the shared `check-app` action |
| `docs/` | User interview notes and user stories |
| `LLM Transcripts/` | Exported development conversation (see [Contributing](#contributing)) |

---

## Product Guide

### Core flow

1. **Sign in with Bluesky** on `/account/`. A profile does not require a paper.
2. **Create a researcher profile.** Enter a name and institution, or pick your author name from a publication search result.
3. **Create a lab.** The creator becomes its owner and first member.
4. **Invite members.** Owners and admins generate an invitation link. The invitee opens it, signs in, creates a profile and clicks **Join lab**.
5. **Add papers.** Search by author name, title, DOI or ORCID iD, then tick papers to add. Each is written as a record to your own PDS.
6. **Share.** Public researcher and lab pages work signed out. They update on page load or **Refresh**, never in the background.

### Lab roles

| Action | Member | Admin | Owner |
|---|:-:|:-:|:-:|
| Leave the lab | ✓ | ✓ | n/a (transfer first) |
| Create invitation links | | ✓ | ✓ |
| Edit lab details | | ✓ | ✓ |
| Remove members | | members only | ✓ (not self) |
| Promote or demote admins | | | ✓ |
| Change member join dates | | | ✓ |
| Transfer ownership | | | ✓ (previous owner becomes admin) |

Rules enforced in `Database.manage_lab`, `edit_lab` and `transfer_lab` ([storage.py](../backend/storage.py)).

### Behaviors worth knowing

- **Lab feed** = publications from *current* members, de-duplicated across coauthors. If a member has a join month (`YYYY-MM`) set, only papers published after that month count for the lab. A member who leaves takes their papers out of the lab feed, but the papers stay on their own profile.
- **Profile deletion** hides the person from the directory but keeps their lab roles and publications. An owner can recreate a profile without orphaning the lab.
- **Lab membership** changes only through the invitation and member endpoints, never through profile fields.
- **Same-name researchers** are told apart by handle in lists. Search results show coauthors and affiliations so people pick the right paper.
- **Lab uniqueness:** a lab is unique by normalized (name, institution). Renaming keeps the lab ID.
- **Institution suggestions** come from [ROR](https://ror.readme.io/docs/api-query). Only the typed text is sent. Choosing a suggestion does not verify anything.
- **ORCID iD** is self-provided, checksum-validated and unique per profile. It is shown as "not verified".
- **PaperTrail import:** after sign-in, the app can read the user's `app.papertrail.paper` records from their PDS and offer them as candidates.
- **Optional institutional email check** (see [Configuration](#configuration)): a code is mailed to an institutional address through Resend. A confirmed profile shows a checkmark. Others show an "i" (self-reported). Changing or deleting the institution clears the check.

### Out of scope for the MVP

Collaborator matching, custom site themes, AI features, and full cross-source paper de-duplication.

### Demo checklist

Run the [core flow](#core-flow) with two accounts in separate browser profiles. Then confirm both public pages while signed out, reload to confirm persistence, and have the member leave to confirm their papers drop out of the lab feed. The automated E2E covers this with simulated Bluesky, so it does not replace one real-account smoke test before a demo.

---

## Architecture

```
Browser ──► FastAPI (backend/app.py) ──► SQLite + encrypted OAuth store  (state dir)
   │              │
   │              ├──► Bluesky OAuth / user's PDS  (publication records)
   │              └──► arXiv, Crossref, OpenAlex, DataCite, ORCID, ROR, Resend
   │
   └─ public pages' JS reads publication records directly from each member's PDS
```

### Static shells and a live backend

`scripts/build.py` renders `web/*.html` templates into `dist/` with `{{PLACEHOLDER}}` substitution. An unfilled placeholder raises an error. The output holds no data: directory and publication lists are empty. Page JS fetches everything from the API on load.

| Build | Flag | Use |
|---|---|---|
| Backend-served | `--with-account` | Local dev, Docker image. Account link is `/account/`. |
| GitHub Pages | `--backend-url` or `OPEN_ARCHIVE_BACKEND_URL` | Account link and API calls go to the hosted backend. Must be an HTTPS origin with no path. |

The backend also renders `/researchers/{id}/`, `/labs/{id}/`, the directories and `/account/` from the same templates, then mounts `dist/` at `/`.

### Data ownership

| Data | Source of truth |
|---|---|
| Researchers, labs, roles, invitations | SQLite in `OPEN_ARCHIVE_STATE_DIR` |
| Publications | Records in each user's own PDS (collection `io.github.12-last-but-not-least.publication`) |
| OAuth credentials, sessions, verification state | Encrypted rows in the same SQLite file (Fernet key in `session.key` in the state dir) |
| Search suggestions | Temporary, per browser session (1 hour). Never the published list |

Publications are read on page load or Refresh. There is no polling job. The browser caches the last good result per account in `localStorage`, shows it marked stale if a PDS is unreachable, and reports the failure.

### Publication record

Schema: [lexicons/publication.json](../lexicons/publication.json). Required fields are `title`, `authors`, `url`, `publishedAt`, `createdAt` and `labIds`. Optional fields are `arxivId`, `doi`, `venue` and `abstract`. The app also writes `projectURL` when available. `labIds` is written as `[]`, and lab feeds are built from membership instead. Record keys are `arxiv-<hash>` or `paper-<hash>`, derived from the paper identifier, so adding the same paper twice is idempotent.

OAuth scope requested: `atproto repo:<collection>?action=create&action=delete`. The app can only create and delete records in its own collection.

### Paper identity and de-duplication

A paper's key is `arxiv:<id>` (version suffix stripped), else `doi:<doi>`, else its URL. The same logic exists in Python (`papers.paper_key`) and JavaScript (`publicationKey` in `web/app.js`). Keep the two in sync.

---

## Backend Reference

Entry point: `python -m backend.serve` (the container `CMD`). `create_app(...)` in [backend/app.py](../backend/app.py) is the factory.

### Modules

| Module | Responsibility |
|---|---|
| `app.py` | Routes, request models, security middleware, HTML rendering of public pages |
| `oauth.py` | AT Protocol OAuth client (PKCE, PAR, DPoP via `atproto-oauth`), Bluesky authorization |
| `storage.py` | SQLite schema and migrations, lab and role logic, encrypted private store, `OAuthStore` |
| `papers.py` | arXiv, Crossref, OpenAlex, DataCite, ORCID and DOI lookup. Ranking, keys, PDS record read/write |
| `papertrail.py` | Reads `app.papertrail.paper` records from the user's PDS for import |
| `affiliation_email.py` | Optional emailed-code institution check through Resend |
| `institutions.py` | ROR institution suggestions |
| `network.py` | SSRF-guarded HTTP transport (public addresses only) and DID/handle resolver |
| `serve.py` | Uvicorn launcher. Fixes volume ownership, then drops root to uid 10001 |

### SQLite tables

| Table | Holds |
|---|---|
| `directory_entries(kind, id, owner, value)` | Researchers and labs as JSON. At most one researcher per owner DID |
| `lab_members(lab_id, did, role, joined_at)` | Roles: `owner`, `admin`, `member` |
| `lab_invites(lab_id, token)` | One active invitation token per lab. Creating a new one replaces it |
| `private_data(key, value, expires)` | Encrypted, expiring: browser sessions, OAuth state and sessions, suggestions, email codes |

### API overview

Public (no sign-in): `GET /api/health`, `GET /data/site.json` (directory, CORS-open), `GET /api/lab-invites/{token}`, `GET /oauth-client-metadata.json` (hosted only), and the HTML pages `/researchers/`, `/labs/`, `/researchers/{id}/`, `/labs/{id}/`, `/account/`.

Session and auth: `GET /api/session` (creates the browser session and returns the CSRF token), `POST /auth/login`, `GET /auth/callback`, `POST /auth/logout`.

Signed in:

| Area | Endpoints |
|---|---|
| Profile | `PUT /api/profile`, `DELETE /api/profile`, `POST /api/profile/author`, `PUT /api/profile/orcid` |
| Email check | `POST /api/profile/affiliation-email`, `POST …/confirm`, `DELETE …` |
| Labs | `POST /api/labs`, `PUT /api/labs/{id}`, `GET /api/my-labs`, `POST /api/labs/{id}/invite`, `/join`, `/members`, `/transfer` |
| Paper search | `POST /api/papers/search`, `/api/arxiv/search`, `/api/doi/lookup`, `/api/papers/papertrail`, `GET /api/suggestions`, `POST /api/institutions/search` |
| Publications | `GET`, `POST` (max 20 per request), `DELETE /api/publications` (all), `DELETE /api/publications/{rkey}` |

Interactive docs are served at `/api/docs`.

### Search behavior (`POST /api/papers/search`)

- A valid ORCID iD queries ORCID only, which finds exactly that person's works.
- A `10.…`, `doi:` or URL query goes to DOI lookup.
- Anything else fans out in parallel to arXiv, Crossref (author and title), OpenAlex (author and title) and DataCite. Results are ranked and de-duplicated, preferring an exact match and the copy that carries author affiliations. The top 20 are returned.
- If some sources fail, results are still returned with a warning. If all fail, the API returns 502.

### Security model

- **Sessions:** an opaque, `HttpOnly`, `SameSite=Lax` cookie (`__Host-` prefixed over HTTPS) maps to a server-side record. Sign-in swaps in a fresh cookie.
- **Mutations** (POST, PUT, PATCH, DELETE) require a matching `Origin`, a valid `X-CSRF-Token`, and a body of 16 KB or less.
- **Rate limits** are per client IP and path, per minute (for example 10 for login, search and lab creation, 20 for profile). They return 429.
- **SSRF:** all outbound requests go through `network.py`, which resolves DNS, rejects private and metadata addresses, connects to the checked IP, and limits redirects. The OAuth library's clients are replaced with it.
- **Secrets:** OAuth tokens never reach the browser and are encrypted at rest. Access logging is off so OAuth codes stay out of logs.
- **Input:** request models use pydantic `extra="forbid"`. The app sets `X-Frame-Options: DENY`, `nosniff` and `no-referrer`. `/api/`, `/auth/` and `/data/` responses are `no-store`.
- **Concurrency:** one worker. Per-browser locks serialize token refresh and PDS writes.
- **Hosting checks** (in `create_app`): hosted mode needs an HTTPS origin and a persistent state dir. On Railway the dir must be inside the mounted volume.

---

## Frontend Reference

No framework or bundler. Plain ES modules.

| File | Role |
|---|---|
| `web/index.html` | Home page and how-it-works steps |
| `web/directory.html` | Researchers and labs lists |
| `web/researcher.html`, `web/lab.html` | Public profile and lab pages (templates filled by the backend) |
| `web/publications.html` | Publications page shell |
| `web/account.html` + `account.js` | Signed-in page: sign-in, profile, labs, invitations, paper search and import, PaperTrail offer |
| `web/app.js` | Public pages: reads the directory from the API and publication records from each member's PDS, merges and filters, renders paged and searchable lists |
| `web/style.css` | Shared styles |

`app.js` resolves each member's PDS from their DID document (`plc.directory` or `did:web`), pages through `listRecords`, validates records, and caches per account. It never needs credentials. The backend appends a content hash (`?v=`) to script URLs so deploys are not served stale.

---

## Testing

| Suite | Location | Scope | Command |
|---|---|---|---|
| Python | `tests/test_backend.py`, `test_hosting.py` | API, auth, roles, persistence across restart, hosting and SSRF rules. Uses `create_app` with injected `oauth_factory` and `searcher` fakes | `python -m pytest -q …` (run `scripts/build.py` first) |
| JS unit | `tests/*.test.js` | Record parsing, merge and filter, directory and account logic, visual-diff | `npm test` |
| Browser screenshots | `tests/browser/` | UI states at desktop and Pixel 7 sizes with intercepted API fixtures. Fails on unexpected network calls or JS errors | `npm run test:browser` |
| Two-account E2E | `tests/e2e/` | Real UI and backend, three browser sessions (owner, member, visitor): login, profile, lab, invitation, join, publish, feeds, leave | `npm run test:mvp` |
| Load | `tests/load/` | Publication list performance page | n/a |

Shared fakes for OAuth, PDS and search live in `tests/support.py`. The E2E server (`tests/e2e/server.py`) runs the real app on `127.0.0.1:8001` with a temporary database, simulating only OAuth, search services and the PDS. API calls are not intercepted. Neither is part of the production image.

None of these can verify live Bluesky authorization or third-party uptime.

### Adding a browser scenario

In `tests/browser/pages.spec.js`, wait for a visible ready state with `expect`, then call `capture(page, testInfo, 'descriptive-name')`. It runs at both sizes and on both PR versions. Fixtures belong in `tests/browser/fixtures.js`, never in `data/` or `web/`. See [tests/browser/README.md](../tests/browser/README.md).

### Visual previews on PRs

Each PR runs the screenshot scenarios against the base commit and the merge result. **Post visual preview** compares them with Pixelmatch and posts one PR comment with the six largest differences. Visual differences are informational and do not fail CI. Browser failures do.

---

## CI/CD and Deployment

| Workflow | Trigger | What it does |
|---|---|---|
| `backend.yml` (Publish backend) | PR, push to `main` | `check-app` (lint, build, pytest, node tests), then Playwright MVP E2E, then Docker build. On `main`, deploys to Railway |
| `pages.yml` (Publish website) | push to `main` | `check-app` with `backend-url`, then publishes `dist/` to GitHub Pages |
| `playwright.yml` (Browser previews) | PR, push to `main` | Screenshot scenarios before and after |
| `visual-preview.yml` | after Browser previews succeeds on a PR | Posts the Pixelmatch comparison. Images are stored on the `pr-preview-images` branch |
| `fix-branch-lint.yml` | manual | Applies lint auto-fixes to a branch (see below) |

`.github/actions/check-app` is the shared step: set up Python and Node, install dependencies, lint, `scripts/build.py`, `pytest`, then `node --test`.

### Fixing lint on a PR branch

Go to **Actions → Fix branch lint → Run workflow**. Leave "Use workflow from" on `main` and enter the PR's source branch as `target_branch`. It pushes one commit if there are fixes. Remaining errors appear in the run log. Pushes made with the built-in token do not trigger other workflows, so re-run checks if needed.

### Railway backend

- The Docker image (`python:3.12-slim`) builds the site with `--with-account`, and runs `python -m backend.serve` as uid 10001.
- A **persistent volume** is required. Set `OPEN_ARCHIVE_STATE_DIR` to a directory inside the mount (default `/data/open-archive`). `serve.py` creates it and drops privileges.
- A public domain is required. Without `OPEN_ARCHIVE_ORIGIN`, the app uses `RAILWAY_PUBLIC_DOMAIN`. Startup fails if the origin isn't HTTPS on Railway.
- `scripts/deploy_backend.py` uploads a clean `git archive` of `HEAD`, writes `backend/revision.txt`, runs `railway up`, then polls `/api/health` until it reports that revision.
- Repository settings: variables `RAILWAY_SERVICE_ID` and `OPEN_ARCHIVE_BACKEND_URL`, secret `RAILWAY_TOKEN`, environment `backend`. If `RAILWAY_SERVICE_ID` is empty, the workflow writes a "deployment not enabled" notice instead of deploying.

### GitHub Pages

Static shells only. Set the repository variable `OPEN_ARCHIVE_BACKEND_URL` so links and API calls go to the backend. The backend serves `/data/site.json` with open CORS for this.

### Data migrations and removed features

Existing directory entries, lab roles, invitations, OAuth credentials and AT Protocol publications are retained across releases. Old claim/tombstone tables are ignored. The bundled example data, JSON import/publish scripts and the legacy name-claim endpoint were removed. `labIds` profile fields and `professorName` creation fields are rejected, and old publication tags do not build lab feeds.

---

## Configuration

| Variable | Required | Purpose |
|---|---|---|
| `OPEN_ARCHIVE_ORIGIN` | hosted | Public HTTPS origin (or `http://127.0.0.1:<port>` locally). Used for OAuth redirects, the Origin check and invitation links |
| `OPEN_ARCHIVE_STATE_DIR` | hosted | Directory for `archive.sqlite3` and `session.key`. Falls back to `RAILWAY_VOLUME_MOUNT_PATH`, then `.local/` |
| `OPEN_ARCHIVE_BACKEND_URL` | Pages build | Hosted backend origin for the static build |
| `PORT` | no | Listen port (default 8000) |
| `FORWARDED_ALLOW_IPS` | no | Trusted proxy IPs (default `127.0.0.1`) |
| `OPENALEX_API_KEY` | no | Sent as a Bearer token to OpenAlex |
| `RESEND_API_KEY` | email check | Sending-only key for a verified domain. Store as a secret |
| `AFFILIATION_EMAIL_FROM` | email check | Verified sender, e.g. `Open Archive <verify@mail.example.org>` |
| `AFFILIATION_EMAIL_DOMAINS` | email check | JSON map of email domain to institution name, e.g. `{"ucsd.edu":"University of California San Diego"}`. Names match ignoring case and extra spaces |
| `RAILWAY_*` | Railway sets these | `RAILWAY_ENVIRONMENT_ID`, `RAILWAY_PUBLIC_DOMAIN` and `RAILWAY_VOLUME_MOUNT_PATH` trigger hosted-mode checks |

### Optional email verification

Off unless the three `RESEND_*`/`AFFILIATION_EMAIL_*` variables are set. Codes are 8 digits, expire after 10 minutes and allow 5 guesses. Each account may request 5 sends per UTC day, and the whole app 90. The profile shows the check date for up to one year. The address goes to Resend for delivery and is not stored. Codes and results live in the encrypted store.

---

## Contributing

### Workflow

- Branch from `main` (names such as `feat/<issue>-<topic>` and `fix/<topic>`). Open a PR. CI must pass.
- Run `npm run lint`, `python scripts/build.py`, both test suites and, for UI changes, `npm run test:browser` before pushing.
- Look at the **Post visual preview** PR comment to confirm UI changes are intended.

### Conventions

- Match the surrounding code's style, comment density and naming. Ruff and ESLint rules are in `ruff.toml` and `eslint.config.js`.
- Python dependencies: edit `requirements.in`, then regenerate the pinned `requirements.txt`. JS dependencies are pinned in `package-lock.json`. Use `npm ci`.
- Never commit researcher, lab or publication examples to `data/` or `web/`. Tests carry their own fixtures.
- New request models should inherit `Input` (`extra="forbid"`) and set length limits.
- Any new outbound HTTP call must use `network.public_client` or `get_json` so SSRF protection applies.
- Any new mutating route is covered by the CSRF and origin middleware automatically. Add it to the rate-limit table in `app.py` if it can be abused.
- Do not enable access logging. Callback URLs contain OAuth codes.

### Transcript maintenance (repo rule from `AGENTS.md`)

At the end of each turn and before every push, export the active conversation:

```sh
python scripts/export_transcript.py --thread-id <active-thread-id>
```

This writes `LLM Transcripts/conversation.txt`. It contains user messages and user-facing replies only, with credentials and local user-directory prefixes redacted and images marked as omitted. Include it in any push commit. A transcript update alone does not justify an unrequested push. If chat history cannot be accessed, say so instead of inventing messages.

---

## Background

- [docs/11-26-interview/11-26-interview_docs_notes.md](11-26-interview/11-26-interview_docs_notes.md): interview with a lab researcher about first impressions of the homepage and account flow.
- [docs/11-26-interview/user_stories.md](11-26-interview/user_stories.md): MVP user stories derived from it. They cover explaining how to join a lab, a "Jump to publications" shortcut, preserved inline abstracts, and clearer "add a paper you authored" wording. Each has acceptance criteria.
- `Open Archive Design Walkthrough.docx` (repo root): design walkthrough.
