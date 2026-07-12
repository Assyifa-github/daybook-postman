# Daybook — Postman API Tests

Postman collection for testing the [Daybook](https://daybook-mern.vercel.app) REST API.

## Quick start

```text
1. Install Postman
2. Import Daybook.postman_collection.json
3. Import Daybook.postman_environment.json
4. Select "Daybook - Production" environment
5. Run folder "01 - Happy Path Flow" via Collection Runner
6. Run folder "02 - Negative / Edge Cases"
7. Run folder "03 - Cleanup"
```

No local server is required — tests run against the live API at `https://daybook-mern.vercel.app`.

---

## Prerequisites

- [Postman Desktop](https://www.postman.com/downloads/) (recommended) or Postman Web
- Internet connection (tests hit the deployed API)
- *(Optional)* [Node.js](https://nodejs.org/) v18+ if you want to run tests from the terminal with Newman

## Files in this folder

| File | Description |
|------|-------------|
| `Daybook.postman_collection.json` | All API requests and automated test scripts |
| `Daybook.postman_environment.json` | Environment variables (`baseUrl`, passwords, etc.) |
| `README.md` | This file |

---

## Setup (Postman GUI)

### Step 1 — Install Postman

Download and install Postman from https://www.postman.com/downloads/, then open the app.

### Step 2 — Import the collection

1. Click **Import** (top-left).
2. Drag `Daybook.postman_collection.json` into the import window (or click **Upload Files**).
3. Confirm **Daybook API** is checked → click **Import**.

You should see **Daybook API** in the left sidebar.

### Step 3 — Import the environment

1. Click **Import** again.
2. Drag `Daybook.postman_environment.json` into the import window.
3. Confirm **Daybook - Production** is checked → click **Import**.

To verify: click **Environments** in the left sidebar → **Daybook - Production** should appear.

### Step 4 — Activate the environment

1. Use the environment dropdown in the **top-right corner** (may show "No Environment").
2. Select **Daybook - Production**.

Click the 👁 eye icon next to the dropdown to confirm variables are loaded:

| Variable | Expected value |
|----------|----------------|
| `baseUrl` | `https://daybook-mern.vercel.app` |
| `password` | `TestPassword123!` |
| `entryMood` | `🙂` |

### Step 5 — Enable cookies

Postman Desktop enables cookies by default. No extra setup is needed — the `token` cookie is stored automatically after Signup or Login.

---

## Run tests locally

### Option A — Collection Runner (recommended)

Use this to run all automated tests in order.

1. Hover over **Daybook API** in the sidebar → click **Run** (▶).
2. In the Runner window, **check only** `01 - Happy Path Flow (Collection Runner)`.
3. Leave **Iterations** at `1`, **Delay** at `0 ms`.
4. Click **Run Daybook API**.
5. Wait for all 10 requests to finish — all tests should pass (green).

Repeat for the remaining folders **in order**:

| Order | Folder | Requests | Expected result |
|-------|--------|----------|-----------------|
| 1 | `01 - Happy Path Flow` | 10 | All tests pass ✅ |
| 2 | `02 - Negative / Edge Cases` | 21 | All tests pass ✅ |
| 3 | `03 - Cleanup` | 1 | Logout succeeds ✅ |

> **Important:** Run Happy Path **before** Negative tests. Happy Path does not logout at the end so the auth cookie stays active for negative tests that require a session.

### Option B — Run a single request manually

1. Make sure **Daybook - Production** environment is selected.
2. Expand **Auth → Signup** (or any request).
3. Click **Send**.
4. Check the **Test Results** tab — assertions should show green ✅.

### Option C — Run from terminal with Newman (optional)

For CI/CD or headless local runs:

```bash
# Install Newman
npm install -g newman

# Navigate to this folder
cd /path/to/daybook-postman

# Run happy path
newman run Daybook.postman_collection.json \
  -e Daybook.postman_environment.json \
  --folder "01 - Happy Path Flow (Collection Runner)"

# Run negative tests (run happy path first in the same session is not possible with separate commands;
# use --export-environment to persist cookies, or run all folders in one command below)

# Run all runner folders in one command
newman run Daybook.postman_collection.json \
  -e Daybook.postman_environment.json \
  --folder "01 - Happy Path Flow (Collection Runner)" \
  --folder "02 - Negative / Edge Cases (Collection Runner)" \
  --folder "03 - Cleanup"
```

Expected Newman output ends with something like:

```text
┌─────────────────────────┬──────────────────┬──────────────────┐
│                         │         executed │           failed │
├─────────────────────────┼──────────────────┼──────────────────┤
│              iterations │                1 │                0 │
├─────────────────────────┼──────────────────┼──────────────────┤
│                requests │               32 │                0 │
├─────────────────────────┼──────────────────┼──────────────────┤
│            test-scripts │               32 │                0 │
├─────────────────────────┼──────────────────┼──────────────────┤
│              assertions │              100+│                0 │
└─────────────────────────┴──────────────────┴──────────────────┘
```

---

## What gets tested

| Category | Count | Coverage |
|----------|-------|----------|
| Happy path | 10 requests | Signup → profile → CRUD entries → change password → delete |
| Negative / edge cases | 21 requests | Invalid input, auth failures, missing fields, not-found |
| **Total** | **32 requests** | Status codes, response messages, cookies, data shape |

Every request has automated assertions for status code, response `message`, JSON structure, cookie handling, and response time.

---

## Collection structure

```text
Daybook API
├── 01 - Happy Path Flow (Collection Runner)   ← run first
├── 02 - Negative / Edge Cases (Collection Runner)
├── 03 - Cleanup
├── Auth          ← manual per-endpoint testing
├── Users
└── Entries
```

---

## Environment variables

| Variable | Auto-set? | Description |
|----------|-----------|-------------|
| `baseUrl` | ❌ | `https://daybook-mern.vercel.app` |
| `email` | ✅ (Signup) | Unique: `postman.{timestamp}.{random}@example.com` |
| `firstName` | ✅ (Signup / Update User) | Dynamic first name |
| `lastName` | ✅ (Signup / Update User) | Dynamic last name |
| `password` | ❌ | Default: `TestPassword123!` |
| `newPassword` | ❌ | Default: `NewTestPassword456!` |
| `userId` | ✅ (Signup / Login) | User ID from response |
| `entryId` | ✅ (Create Entry) | Entry ID — cleared after Delete |
| `entryDate` | ✅ (Create Entry) | Today's date (`YYYY-MM-DD`) |
| `entryTitle` | ✅ (Create Entry) | Max 20 characters |
| `entryMood` | ❌ | Emoji: `🙂` (`😔` or `😡` also valid) |
| `entryContent` | ✅ (Create Entry) | Dynamic content |
| `searchText` | ✅ (Create Entry) | Search keyword |

---

## Authentication

The API uses an HTTP-only JWT cookie named `token`.

- **Signup** and **Login** set the cookie automatically.
- Postman stores cookies per domain — no manual token copy needed.
- Requests without a valid cookie return `401 Unauthorized`.

---

## API endpoints

**Auth required?** — `Yes` means you must be logged in (active `token` cookie). `No` means the endpoint is public.

### Auth — `/api/auth`

| Method | Endpoint | Auth required? | Description |
|--------|----------|----------------|-------------|
| `POST` | `/signup` | No | Register + auto login |
| `POST` | `/login` | No | Login with email & password |
| `POST` | `/logout` | No | Clear session cookie |
| `PUT` | `/change-password` | Yes | Change password |

### Users — `/api/users`

| Method | Endpoint | Auth required? | Description |
|--------|----------|----------------|-------------|
| `GET` | `/me` | Yes | Get user profile |
| `PUT` | `/me` | Yes | Update first/last name |

### Entries — `/api/entries`

| Method | Endpoint | Auth required? | Description |
|--------|----------|----------------|-------------|
| `POST` | `/` | Yes | Create entry |
| `GET` | `/` | Yes | List all entries |
| `GET` | `/:id` | Yes | Get entry by ID |
| `PATCH` | `/:id` | Yes | Update entry |
| `DELETE` | `/:id` | Yes | Delete entry |
| `GET` | `/search?text=` | Yes | Search title & content |

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Environment not showing | Re-import `Daybook.postman_environment.json`, then select it top-right |
| All requests return 401 | Re-run **01 - Happy Path Flow** to get a fresh auth cookie |
| Signup 422 duplicate | Re-run Signup — it generates a new unique email each time |
| Create Entry fails on mood | `entryMood` must be emoji `🙂`, not text `"happy"` |
| Create Entry fails on title | Title max 20 chars (handled by pre-request script) |
| `entryId` is empty | Run **Create Entry** before Get/Update/Delete by ID |
| Negative tests fail after logout | Run Negative tests **before** Cleanup, not after |

---

## References

- Live app: https://daybook-mern.vercel.app
- Source code: https://github.com/TheNileshNishad/daybook
