# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy, PostgreSQL, Alembic migrations,
GraphQL on Strawberry, and JWT login with roles (Labs 4–9, “Advanced Web Technologies”).

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer.

Once, as the `postgres` superuser, create the role and the database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

Then, from the project folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Generate a 256-bit (64 hex chars) SECRET_KEY and put it into .env:
python -c "import secrets; print(secrets.token_hex(32))"
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
python seed_users.py
fastapi dev main.py
```

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql.

Demo users (course passwords; a real project never publishes them):

| E-mail | Role | Password |
|--------|------|----------|
| admin@example.com | admin | admin-demo-password |
| aigerim@example.com | student (student 1) | aigerim-demo-pass |
| daniyar@example.com | student (student 2) | daniyar-demo-pass |
| asel@example.com | student (student 3) | asel-demo-password |

`seed.sql` also clears `users`: after it, always run `python seed_users.py`.

## Access matrix

The codes come from `python try_access.py` (14 of 14 as expected). The “—” cell: the
administrator has no student profile, so there is nobody to enroll “for yourself”.

| Request | Anonymous | Student | Administrator |
|---------|-----------|---------|---------------|
| `GET /courses` | 200 | 200 | 200 |
| `GET /me` | 401 | 200 | 200 |
| `GET /enrollments` | 401 | 403 | 200 |
| `POST /enrollments`, for yourself | 401 | 201 | — |
| `POST /enrollments`, for another | 401 | 403 | 201 |

## Open spots

Found by `scan_routes.py` and `scan_graphql.py`; not closed in this lab.

| Route or field | Verdict | How to close it |
|----------------|---------|-----------------|
| `GET /` | by design: public health/status endpoint | no need to close it |
| `GET /courses` | by design: the course catalog is open to everyone | no need to close it |
| `GET /courses/{id}` | by design: public course details | no need to close it |
| `POST /courses/{id}/like` | a hole: an anonymous caller can inflate the likes counter | require `CurrentUser` and enforce one like per user in the DB |
| `POST /students` | a hole: anyone can create arbitrary student records | require `AdminUser` (or move into an authenticated registration flow) |
| `GET /students/{id}` | a hole: exposes any student's profile and e-mail without login | require `CurrentUser` and `can_access_student(user, student_id)` (403 for others) |
| `GET /students/{id}/enrollments` | a hole: leaks any student's course enrollments to anonymous callers | require `CurrentUser` and `can_access_student(user, student_id)` (self or admin) |
| `GET /stats/courses` | by design: aggregate enrollment counts per course contain no personal data | no need to close it (or add `AdminUser` if analytics should be internal) |
| GraphQL `courses` | by design: the course catalog is public | no need to close it |
| GraphQL `course` | by design: public course details | no need to close it |
| GraphQL `student` | a hole: exposes any student's name and enrollments without a token (though `email` is hidden) | require `IsAuthenticated` and check `can_access_student(user, parse_id(id))` |
| GraphQL `enrollments` | a hole: returns all students' enrollments to anyone, bypassing the REST `GET /enrollments` restriction | add `permission_classes=[IsAdmin]` (or scope to the caller's own enrollments for students) |
| GraphQL `Course.enrollments` | a hole: leaks all enrollment rows for every public course | add `permission_classes=[IsAdmin]` (expose only an aggregate count publicly) |
| GraphQL `Student.enrollments` | a hole: exposes another student's enrollments on `Student` | add `permission_classes=[IsSelfOrAdmin]` on `StudentType.enrollments` (make nullable) |
| GraphQL `enroll` | a hole: allows an anonymous caller to enroll any student in any course, bypassing REST protection | require `IsAuthenticated` and move owner/role checks into the shared service layer (or derive `student_id` from `user.student_id` for students) |
| GraphQL `likeCourse` | a hole: allows anonymous callers to inflate course likes | require `IsAuthenticated` and enforce one like per user in `services.like_course` |

## Threat table

| Where | What can break | How it is covered | How I checked |
|-------|----------------|-------------------|---------------|
| The login form | Account enumeration via different error messages or faster responses for unknown e-mails; brute-force password guessing | `auth.py`: uniform `401 Incorrect email or password` with `WWW-Authenticate: Bearer`; `authenticate()` always verifies `DUMMY_HASH` (`security.py`) when the e-mail is missing. Brute-force rate limiting is deliberately open (see below). | `try_auth.py` (6 of 6); Experiment 2 (`try_timing.py`): with `DUMMY_HASH` medians are 31.7 ms vs 32.2 ms (without it: 2.6 ms vs 31.5 ms, ~12.1× faster for unknown e-mail) |
| Passwords and the key | Plaintext password leak from DB dump; weak/fast hashes cracked offline; missing or weak JWT signing key; committing secrets to git | `security.py`: Argon2id via `PasswordHash.recommended()` (`m=65536, t=3, p=4`, unique salt per hash); `config.py`: required `secret_key` with `Field(min_length=32)` and no default; `.gitignore` excludes `.env`, `.env.example` leaves `SECRET_KEY=` empty | `check_users.py` (4 of 4, all `$argon2id$`); Experiment 1: missing key → `Field required`, `SECRET_KEY=short` → `at least 32 characters`, Argon2id hash took 43 ms and two hashes of the same password differed (`h1 == h2` is `False`) |
| Token and role | Forged, expired, unsigned (`alg: none`), or cross-service tokens; stale admin rights lingering in a token after demotion; reading secrets from base64url payload | `security.py`: HS256 JWT with `sub` (string), `iss="course-catalog-api"`, `iat`, `exp` (15 min), verified with `algorithms=[ALGORITHM]`, `issuer=ISSUER`, `options={"require": ["exp", "sub", "iss"]}`; `auth.py` loads `User` from DB on every request; payload holds only user ID, no secrets | Experiment 3 (`try_tokens.py`): 9 of 9 normally vs 3 of 9 with `verify_signature=False` (forged tokens became `admin@example.com`); Experiment 4: demoting admin in DB immediately flipped `GET /enrollments` from `200` to `403` on the same token (and vice versa for student) |
| Permissions on objects | BOLA (enrolling another student), students reading all enrollments, leaking private GraphQL fields through alternate paths, forgotten open routes | `auth.py`: `AdminUser` (`require_admin`) and `can_access_student(user, student_id)` shared by REST (`main.py`) and GraphQL (`graphql_api.py`); `IsAuthenticated`, `IsAdmin`, nullable `Student.email` with `IsSelfOrAdmin`; `scan_routes.py` & `scan_graphql.py` detect open endpoints | `try_access.py` (14 of 14); Experiment 5: removing owner check dropped matrix to 13 of 14 and let Aigerim enroll Daniyar; `try_graphql_access.py` (9 of 9); Experiment 6: path-only check leaked e-mails (7 of 9), non-nullable field nulled parent/data; scanners listed all 16 open spots |
| Cookie and Next.js | Token theft via XSS (`localStorage` / readable cookie), CSRF, or bypassing optimistic middleware with a forged cookie | `course-catalog/lib/session.ts` (`server-only`): `session` cookie with `httpOnly: true`, `secure: true`, `sameSite: "lax"`, `path: "/"`, `maxAge: 900`; two layers: `proxy.ts` (quick cookie-existence redirect) + `lib/dal.ts` `verifySession()` calling `GET /me` | Browser check in Chrome: all flags verified, `document.cookie` is `""`; Experiment 7: no cookie stopped by `proxy.ts` (307, no API call), forged cookie stopped by `verifySession()` (307 + API `GET /me 401`); removing `verifySession()` opened `/account` with `200` on a forged cookie |
| Logout and lifetime | Stolen JWT remains valid after the user clicks “Log out” because logout only deletes the browser cookie | Access token lifetime is capped at 15 minutes (`access_token_minutes = 15`), matching `maxAge: 900`. Early server-side revocation is deliberately open (see below). | Experiment 8: after clicking “Log out”, the `session` cookie was deleted and `/account` redirected to `/login`, but calling `GET /me` directly with the previously copied JWT still returned `200` with Aigerim's profile |

Deliberately not closed:

- **Limiting login attempts:** currently `/auth/login` has no rate limiter, so brute-force speed is bounded only by Argon2id latency (~32–43 ms per attempt). In-process memory counters break as soon as multiple server workers/processes run (each worker tracks its own count, multiplying allowed attempts and losing state on restart), so in production the counter should live in a shared store such as Redis (fast, native TTL) or a dedicated database table if avoiding extra infrastructure. Locking solely by e-mail address is a bad idea because an attacker can deliberately trigger lockouts for legitimate users (denial of service); instead, combine per-IP and per-(IP, e-mail) sliding-window limits with progressive backoff.
- **The token after “Log out”:** clicking “Log out” guarantees that the `session` cookie is erased in the browser and `/account` will no longer open there, **but does not guarantee** that a copied or stolen JWT stops working before its 15-minute `exp`. For this project, the cleanest revocation mechanism is a `token_version` integer column on `users` embedded as a `ver` claim in the JWT and incremented on logout-all: it adds **zero** extra database queries because `get_optional_user()` already fetches `db.get(User, user_id)` on every request (trade-off: it revokes all devices at once rather than one session). If per-device logout is required later, use short-lived access tokens (5–15 min) paired with DB-stored revocable refresh tokens or a `jti` denylist in Redis/PostgreSQL (price: extra storage, lookup, and expired-entry cleanup).

## Experiment log

| No. | Experiment | What I saw | Cause | How I fixed it |
|-----|------------|------------|-------|----------------|
| 1 | no key, a short key; two hashes of one password | Missing `SECRET_KEY` → `ValidationError: Field required`; `SECRET_KEY=short` → `String should have at least 32 characters`. Argon2id hash took `43 ms` (`$argon2id$v=19$m=65536,t=3,p=4`), `h1 == h2` was `False`, both verified `True`, wrong password `False`. | `config.py` requires `secret_key` with `min_length=32` and no default so weak/hardcoded keys can never silently sign tokens; Argon2id generates a fresh random salt per hash and uses memory-hard work (unlike fast SHA-256, which GPUs crack at billions/sec). | Restored the 64-character random `SECRET_KEY` in `.env` (gitignored). |
| 2 | login time with and without `DUMMY_HASH` | With `DUMMY_HASH`: unknown `31.7 ms`, known `32.2 ms`. Without `DUMMY_HASH`: unknown `2.6 ms`, known `31.5 ms` (~12.1× faster for unknown e-mail). Also decoded a real JWT via base64url without the key (`sub: "2"`, `iss: "course-catalog-api"`, `exp - iat = 900`, signature length 43) — proving JWT is signed, not encrypted. | Returning early when `user is None` skips Argon2id verification (~30 ms), creating a measurable timing side-channel that reveals registered e-mails even when the 401 text is identical. | `git restore auth.py` (restored `DUMMY_HASH` verification; medians returned to `32.0 ms` vs `31.8 ms`). |
| 3 | nine forged tokens; signature check turned off | Normally `9 of 9 as expected` (all 8 forgeries got `401 Invalid or expired token`). With `verify_signature: False`: `3 of 9 as expected` — 6 cases became `FAIL`, and both `payload edited, old signature` and `alg none, no signature` succeeded as `200 admin@example.com`. | Disabling signature verification in PyJWT also skipped expiry, issuer, and required-claim checks, letting anyone craft an admin token in seconds; only `int("abc")` and `db.get(User, 999)` still failed. Signature verification + `algorithms=[ALGORITHM]` is the foundational check. | `git restore security.py` (`try_tokens.py` returned to `9 of 9 as expected`). |
| 4 | the role changes in the database, the token is the same | Admin token on `GET /enrollments`: `200` → DB `UPDATE role='student'` → `403` → restored `'admin'` → `200`. Aigerim's token: `403` → DB `UPDATE role='admin'` → `200` → restored `'student'` → `403`. | The JWT carries only `sub` (user ID), and `get_optional_user()` loads `User` from PostgreSQL on every request, so `require_admin` checks live DB state rather than stale token claims. | Restored original roles in `users` (`admin` for admin, `student` for Aigerim). |
| 5 | the owner check in `POST /enrollments` removed | `try_access.py` dropped to `13 of 14 as expected` (`POST /enrollments, for another` for student became `201 (want 403)`). Using Aigerim's token, `POST /enrollments` with `studentId: 2` returned `201 Created` and inserted enrollment `id=20` for Daniyar Bekov in `web-security`. | BOLA: authentication (`CurrentUser`) verified who called the API, unlike Experiment 3's forged tokens, but without `can_access_student()` the server blindly trusted `studentId` from the request body. | Deleted the test enrollment from DB and ran `git restore main.py` (`14 of 14 as expected`, 6 enrollments in DB). |
| 6 | the path closed, not the field; the closed field not nullable | Part a (only `students` closed, plain `email: str`): `7 of 9` — `student(2).email` leaked `daniyar@example.com` and `enrollments → student.email` returned `4 shown, 0 hidden`. Part b (`email: str` with `IsSelfOrAdmin`, non-nullable): `7 of 9` (`?` on both); raw GraphQL returned `{"data":{"student":null},...}` and `{"data":null,...,"path":["enrollments",2,"student","email"]}`. | GraphQL exposes the same type via multiple paths (`student(id)`, `enrollments`), so protection must sit on **the field of the type**, not on **a single root query**. A denied non-nullable field bubbles null up to the nearest nullable ancestor, wiping valid sibling fields (`name`) or the entire response. | `git restore graphql_api.py` (kept `email: str \| None` with `permission_classes=[IsSelfOrAdmin]`; `9 of 9 as expected`). |
| 7 | a forged cookie; protection only in `proxy.ts` | Chrome DevTools showed `session` cookie with `HttpOnly=true`, `Secure=true`, `SameSite=Lax`, `Path=/`, `Max-Age=900`, and `document.cookie === ""`. Part a: no cookie → `307 /login` (no API call); forged cookie → `307 /login` (API logged `GET /me 401`). Part b (without `verifySession()`): no cookie → `307`, forged cookie → `200 Secret account data`. | `proxy.ts` only checks whether a `session` cookie exists (optimistic check) and cannot verify the JWT signature; `verifySession()` is the real check that calls `GET /me` and validates the token against the API. | `git restore app/account/page.tsx` in `course-catalog` (forged cookie returned `307 /login` again). |
| 8 | the token after “Log out” | Clicking “Log out” deleted the `session` cookie and redirected `/account` to `/login`, yet sending the copied cookie value in `Authorization: Bearer <token>` to `GET /me` still returned `200 {"id":2,"email":"aigerim@example.com","role":"student","studentId":1}`. | Stateless JWTs have no server-side session list; deleting the browser cookie stops that browser from sending the token, but the token string itself remains valid at the API for up to 15 minutes until `exp`. | Documented the guarantee vs limitation and revocation options (`token_version` / short TTL + refresh token / `jti` denylist) in the Threat table above. |

## Decisions

- **Role read from the database on every request (not stored in the JWT):** we pay one extra primary-key `SELECT` on `users` per authenticated request (visible in `try_n_plus_1.py`, where GraphQL queries rose from 3 to 4). In return, role changes and user deletions take effect immediately without waiting 15 minutes for tokens to expire, as proved in Experiment 4. For a low-risk service where admins rarely change, putting the role in a short-lived token (e.g., 5 minutes) can save DB load; for a bank or sensitive system, reading live permissions from the DB (or checking a fast revocation store) is essential.
- **Closed GraphQL field is nullable and protected on the type, not the root query:** the protection sits on **the field of the type (`Student.email`)**, not on **a root query (`students`)**, because GraphQL graphs allow reaching `Student` through multiple paths (`student(id)`, `enrollments → student`) — closing only one door leaves the others wide open (Experiment 6a). Making the field nullable (`str | None`) ensures that denying a private field sets only `email: null` with an entry in `errors`, instead of bubbling up and nulling the whole `student` object or the entire `data` payload (Experiment 6b).
- **`proxy.ts` checks only cookie presence while `verifySession()` stands next to the data:** `proxy.ts` is an optimistic gate that redirects anonymous visitors to `/login` before rendering without hitting the API, which improves UX and saves server work. It is not enough for security because any forged cookie named `session` passes it (Experiment 7b); placing `verifySession()` directly in the data access layer ensures every protected page and Server Action cryptographically validates the token and checks the database via `GET /me`.

## Bonus

### Task 1. Closed by default: a router with a dependency

Added a demonstration `protected = APIRouter(dependencies=[Depends(get_current_user)])` with `GET /secret` returning `{"ok": True}`. Without any auth parameter in the handler itself:

- `curl -i localhost:8000/secret` returned `401 Unauthorized` with `www-authenticate: Bearer` and `application/problem+json` (`"detail":"Not authenticated"`).
- With a valid Bearer token it returned `200 {"ok":true}`.
- `python scan_routes.py` automatically picked up the new route as `GET /secret  401  200  200` and excluded it from the “open without a token” list.

After the experiment `/secret` was removed as instructed. Moving forward:

- **Move into `protected` (closed by default):** `POST /courses/{course_id}/like`, `POST /students`, `GET /students/{student_id}`, `GET /students/{student_id}/enrollments`, `GET /me`, `GET /enrollments`, and `POST /enrollments` (plus admin-only sub-router with `Depends(require_admin)` for admin routes).
- **Keep outside `protected` (deliberately public):** `GET /`, `GET /courses`, `GET /courses/{course_id}`, `GET /stats/courses`, and `POST /auth/login` (public catalog, health check, and authentication entry point).

### Task 2. Hashes get old: `verify_and_update`

Replaced `password_hash.verify(...)` in `auth.authenticate()` with `password_hash.verify_and_update(...)`, saving `new_hash` only when `user and valid and new_hash`.

- **Parameters before vs after:** replaced Daniyar's hash with weak Argon2id parameters (`$argon2id$v=19$m=1024,t=1,p=1$` — 1 MiB, 1 pass, 1 thread). A failed login (`401`) left it untouched; the first successful login (`200`) transparently upgraded it to the recommended parameters (`$argon2id$v=19$m=65536,t=3,p=4$` — 64 MiB, 3 passes, 4 threads), and a second login did not rewrite the hash again.
- **Why at login:** hashing is one-way, so login is the only moment the server receives the user's plaintext password and can recompute a stronger hash.
- **Dormant accounts:** users who do not log in for years keep their outdated hashes in the database; in production this is mitigated by expiring/forcing password resets on dormant accounts or wrapping stored hashes with a stronger server-side keyed layer (e.g., HMAC/AEAD pepper).

### Task 3. Log out on all devices: `token_version`

Added `token_version` (`server_default=text("0")`) to `User` via migration `0004_add_token_version.py`, embedded `"ver": version` into JWTs in `security.py`, checked `user.token_version != version` inside `get_optional_user()`, added `POST /auth/logout-all` (`204`), and added `"ver": 0` to `try_tokens.py`.

- **Verification:** before adding `"ver": 0` to `try_tokens.py`, the old token failed (`8 of 9 as expected`); after adding it, `try_tokens.py` returned `9 of 9 as expected`. Calling `GET /me` with Aigerim's token (`ver=0`) returned `200`, `POST /auth/logout-all` returned `204` and incremented `users.token_version` for `aigerim@example.com` to `1`, repeating `GET /me` with the same token immediately returned `401 Invalid or expired token`, and logging in again issued a working token with `ver=1` (`200`).
- **What it guarantees vs what it still does not:** “Log out on all devices” now guarantees immediate server-side revocation of every previously issued token for that user (even if stolen or copied before `exp`) with **zero** extra database queries per request (since `get_optional_user` already loads the user row). It still does **not** allow revoking a single device's token independently without kicking out all other active sessions for the same user.
- **How the frontend “Log out” button would change:** in `course-catalog/app/account/actions.ts`, the Server Action would first read the token from the `session` cookie (`readToken()`) and call `POST ${API_URL}/auth/logout-all` with `Authorization: Bearer ${token}` before calling `deleteSession()` and `redirect("/login")` (or keep “Log out” local to the browser and provide a separate “Log out on all devices” button calling `/auth/logout-all`).
