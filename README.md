# yourspace

A self-hosted social platform written in Rust. Server-rendered HTML, threaded posts, reposts, stories and saved posts, public / friends-only / private visibility for each part of an account and for each individual post, notifications, media with automatic sensitive-content filtering, realtime chat, and a mod/admin toolset. Anyone can browse public content without an account. Everything runs in Docker.

---

## 1. Decisions at a glance

| Question | Decision | Why |
|---|---|---|
| Database | **PostgreSQL** (+ `pgvector`, `pg_trgm`) | Your data is relational. Follows are a 1-hop edge table, threads are a `parent_id` tree. Postgres also gives you full-text search, vector search, transactions for counters/polls and one thing to back up. Neo4j adds a second store that must be kept in sync, for graph queries you don't have yet. |
| Neo4j? | **Not now** | Revisit only for "people you may know" / graph recommendations at very large edge counts. It can be added later as a read-only projection fed from Postgres. |
| Message queue | **RabbitMQ for background jobs only** | Moderation, captioning, embeddings, thumbnails, transcoding, outgoing email, data exports and account purges. Not for chat delivery. |
| Realtime chat | **WebSocket on the app + Redis pub/sub** | App is horizontally scaled, so a message received by replica A must reach a user connected to replica B. Messages are persisted in Postgres first, then published. |
| Cache | **Both, layered**: `moka` (in-process L1) + **Redis** (shared L2) | L1 is nanoseconds but per-replica. L2 is shared across replicas and also holds rate-limit state and pub/sub. See §6. |
| Load balancer | **nginx** (don't write your own) | Battle-tested, handles WebSocket upgrade, rate limiting, caching and `X-Accel-Redirect` file serving. |
| Frontend | **Server-rendered HTML (Askama templates) + HTMX** + small vanilla JS | Matches your "render and send" goal. JS only for emoji autocomplete, tag chips, WebSocket glue. |
| Media storage | **Shared Docker volume**, served by nginx; files named by SHA-256 and never deleted automatically | Simple, deduplicated and recoverable. Switch to MinIO/S3 when you outgrow a single host. |
| Edit history | **Revision tables** for posts and profiles, visible to the owner and admins | Nothing is lost on edit, and normal queries never touch the history (§3.9). |
| Media/AI | **Ollama**: vision model for captions + text embedding model for search | Plus a dedicated NSFW classifier for the actual hide/show decision (see §7). |
| Anonymous browsing | **Allowed**, read-only, public content only | Logged-out visitors see what the visibility rules allow (§3.3). Responses for visitors without a session cookie can be cached by nginx (§6). |
| Privacy model | **Three levels (`public`, `friends`, `private`) per account section and per post** | No public/private account switch. The account setting is the ceiling and an individual post can only narrow it, so `private` posts setting + `public` post = private. Replies inherit the visibility of their thread's root post (§3.2). |
| Notifications | **Own `notifications` table + bell popup, separate from chat** | Chat has its own icon and unread badge, so message floods never bury replies or requests. Repeated events are grouped (§8.2). |
| Trending | **Separate page from Discover** | Trending is the same for everyone and cheap to cache; Discover is exploratory and personalized when logged in (§4.3). |
| Limits and flags | **Global limits and feature flags in `.env`** | Video 50 MB / 10 min, image 50 MB, plus switches for heavy parts such as the AI moderation worker (§13). |
| Mentions | **`@username` in posts, stored in `post_mentions`** | Renders as a link, notifies only people who may see the post, and respects a per-user `mention_policy` (§4.2). |
| Bans | **Three kinds in one `bans` table**: account, soft IP, hard IP | Account ban view-deletes everything and is reversible; soft IP ban blocks login/register; hard IP ban is enforced in nginx so banned bots cost the app nothing (§3.7). |
| Friends | **Derived, not stored** | Two accepted follows in opposite directions. No extra table to keep in sync (§3.4). |
| Block / mute | **Separate `blocks` and `mutes` tables** | Block hides everything in both directions, mute only quiets feeds and stories (§3.5). |
| Reports | **`reports` table + mod queue** | Users report posts, AI flags land in the same queue (§7). |

---

## 2. Architecture

```mermaid
flowchart LR
    B[Browser] --> N[nginx<br/>LB + rate limit + X-Accel]
    N -->|pages, /ws, /media auth| A1[app replica 1]
    N --> A2[app replica 2]
    N -. internal file serve .-> M[(media volume)]

    A1 & A2 --> PG[(PostgreSQL)]
    A1 & A2 --> R[(Redis<br/>cache, pub/sub, rate state)]
    A1 & A2 -->|publish jobs| MQ[[RabbitMQ]]

    MQ --> W[worker]
    W --> PG
    W --> M
    W --> O[Ollama<br/>vision + embeddings]
```

Two Rust binaries and a shared library in one Cargo workspace:

- **`web`**: axum HTTP + WebSocket, renders HTML, enforces auth/roles, publishes jobs.
- **`worker`**: consumes RabbitMQ, calls Ollama / ffmpeg, writes results to Postgres.
- **`core`**: library used by both: models, database access, visibility rules, config and job types.

Suggested crates: `axum`, `tokio`, `tower-http`, `sqlx` (Postgres, compile-time checked), `askama`, `ammonia` (sanitizes rendered post HTML), `argon2`, `lapin` (RabbitMQ), `redis`/`deadpool-redis`, `moka`, `reqwest` (Ollama), `image`, `tracing`.

---

## 3. Roles, privacy and visibility

### 3.1 Roles and permissions

| Action | user | mod | admin |
|---|:--:|:--:|:--:|
| Post, reply, like, follow, vote, chat | ✅ | ✅ | ✅ |
| Edit/delete **own** posts, profile, settings | ✅ | ✅ | ✅ |
| See view-deleted posts | ❌ | ✅ | ✅ |
| View-delete any post (soft delete) | ❌ | ✅ | ✅ |
| Restore a view-deleted post | ❌ | ✅ | ✅ |
| Hard-delete a post (row removed) | ❌ | ❌ | ✅ |
| Admin panel | ❌ | ❌ | ✅ |
| Edit any account (name, bio, pic, role, ban), see who they follow | ❌ | ❌ | ✅ |
| See extra post info (IP/session, moderation labels, audit trail) | ❌ | ❌ | ✅ |
| Repost, post stories, block / mute accounts | ✅ | ✅ | ✅ |
| Report a post | ✅ | ✅ | ✅ |
| Review the report queue and AI-flagged posts, resolve or dismiss reports | ❌ | ✅ | ✅ |
| View-delete a story | ❌ | ✅ | ✅ |
| See things an account restricted to `friends` or `private` (when not a friend) | ❌ (own account and friends only) | ❌ | ✅ |
| Send site announcements and system notices | ❌ | ❌ | ✅ |
| Ban accounts and IPs (account ban, soft IP ban, hard IP ban, §3.7) | ❌ | ❌ | ✅ |

**View-delete** = `posts.deleted_at` is set. Normal queries use the `public_posts` view (`deleted_at IS NULL`); mods and admins query `posts` directly. A user deleting their own post or story is also a view-delete (`deleted_by` = the author), so an admin can restore it. **Hard delete** removes the row; `ON DELETE CASCADE` cleans up replies, likes, tags, revisions and media links, but never the media itself (§7.1). Every mod/admin action writes to `audit_log`.

Mods are ordinary users when it comes to **restricted** content (the "friends / private" row above). They can still act on a specific post that reaches them through the report queue or an AI flag, but only that post.

Role and visibility checks are enforced in one place (an axum extractor plus a single `Viewer` value, `Anonymous | User { id, role }`, passed into every query function), never only in templates and never re-implemented per handler.

### 3.2 Visibility levels

Every restrictable thing has one of three levels (`visibility_level` enum):

| Level | Who can see it |
|---|---|
| `public` | Everyone, including anonymous visitors |
| `friends` | The owner and their **friends** (mutual accepted follows, §3.4) |
| `private` | The owner only (admins can still see it) |

**Account sections.** Each section has its own level in `user_privacy`: `posts_visibility`, `likes_visibility`, `follows_visibility` (the followers / following lists), `reposts_visibility` and `stories_visibility`. They are independent, so an account can have public posts, friends-only likes and private follows. Name, username, bio, **avatar** and date joined are always visible to everyone who has not been blocked.

There is no separate "private account" switch. A "private account" is simply every section set to `private`; the registration page offers that as a preset (below).

**Per-post visibility.** Each **thread-start post** also has its own `visibility` (`public | friends | private`), chosen in the composer and editable later. It is a different thing from the account setting, and they combine like this: **the account setting is the ceiling, and a post can only narrow it, never widen it.** The effective visibility is the stricter of the two:

| Account `posts_visibility` | Post `visibility` | Effective |
|---|---|---|
| public | public | public |
| public | friends | friends |
| public | private | private |
| friends | public | **friends** |
| friends | private | private |
| private | public | **private** |
| private | friends | **private** |

So an account whose posts are `private` only has private posts, even if every single post is marked public. Effective visibility is computed at read time, so changing the account setting later applies to every existing post immediately, without rewriting rows. New posts default to `public`, which means the account setting alone decides unless the author narrows a specific post.

**Replies have no visibility of their own.** A reply always has the visibility of its **root post** (the thread start), and this cannot be changed per reply. The composer shows no selector for replies, only a note such as "Friends only, because the thread is friends only". If the root's effective visibility changes (the author edits the post or the account setting), the whole thread follows. Posting a reply requires being able to view the root. (`posts.visibility` is therefore only set on thread-start posts, see §4.2.)

**Per-story visibility.** Stories work the same way as posts: each story has its own `visibility` (`public | friends | private`, default `public`, editable while the story is live), and the account's `stories_visibility` is the ceiling. The effective level is the stricter of the two, using the same table as above.

**Reposts and likes.**

- Only posts whose effective visibility is `public` can be reposted. A repost is listed according to `reposts_visibility`, and only to viewers who can also see the original.
- `likes_visibility` controls who can see which posts a user has liked, and their entry in a post's likers list. Like counts stay visible.

**Follow approval** (`require_follow_approval`, default off) is a separate setting, see §3.4.

**Registration.** Right after sign-up the user is redirected to `/welcome/privacy`. Until that page is submitted (`privacy_onboarded = false`) every section behaves as `private` and logged-in navigation keeps redirecting there, so nothing is exposed if someone closes the tab. The page offers three presets (**Public**, **Friends only**, **Private**) that fill all five section selectors plus the follow-approval checkbox, and each selector can then be changed individually. Presets are UI only and are not stored.

**Future features.** When a new section is added later, its column is backfilled with the **strictest** level among the account's existing sections, so nobody is exposed by a feature they never saw. Everyone can change it afterwards.

### 3.3 Who can see what

| Viewer | Always visible (name, username, bio, avatar, joined) | `public` | `friends` | `private` |
|---|:--:|:--:|:--:|:--:|
| Owner | ✅ | ✅ | ✅ | ✅ |
| Admin | ✅ | ✅ | ✅ | ✅ |
| Friend (mutual accepted follow) | ✅ | ✅ | ✅ | ❌ |
| Any other logged-in user, **including mods** | ✅ | ✅ | ❌ | ❌ |
| Anonymous visitor | ✅ | ✅ | ❌ | ❌ |
| Blocked either way (§3.5) | ❌ (profile not found) | ❌ | ❌ | ❌ |

A user who follows you but is not your friend counts as "any other user": they only see your `public` things.

One predicate, `can_view(viewer, owner, level)`, is applied everywhere: profile tabs, feeds, trending, search, discover, direct post links and thread pages. For posts, `level` is the effective visibility from §3.2. A thread page requires being able to view the thread's root post, and everyone who can view the root can view the whole thread (replies inherit the root's visibility, §3.2); only blocks and view-deletes hide individual replies. On the reply author's own profile, a reply is listed only if the viewer can see the thread **and** the author's `posts_visibility` allows them (assumption, see §15). Counters (like count, repost count, follower count) stay visible; the *lists* behind them follow the levels.

### 3.4 Following, approval and friends

- `follows.status` is `pending` or `accepted`. Following an account without approval inserts `accepted` directly. With approval it inserts `pending` and the button shows "Requested" (cancelling deletes the row).
- The owner handles requests in `/follow-requests` (or inline in the notifications popup, §8.2). Accept sets `accepted`, decline deletes the row. Pending follows do not count in `follower_count` / `following_count`.
- **Turning approval on** does not touch existing followers.
- **Turning approval off** opens a dialog about requests that are still pending, with three radio buttons: **Stay pending** (default), **Reject all** and **Accept all**.
- **Friends** = two `accepted` follows in opposite directions. It is derived by query (the `follows (followee_id, follower_id)` index already covers it), shown as a "Friends" badge, and powers the `friends` visibility level and the **Friends feed** (§4.3). Unfollowing or blocking ends the friendship, and anything the other person could see only as a friend becomes hidden from them again.

### 3.5 Block and mute

| | Mute | Block |
|---|---|---|
| Direction | One-way (muter stops seeing the muted account's content) | Both directions: neither side can see the other |
| Posts and stories | Hidden from feeds, discover, search and the story tray | Hidden everywhere |
| Replies in threads | Still shown | Hidden: you cannot see them in a comment section, and they cannot see yours |
| Profile | Still visitable | Not visitable (behaves as not found) |
| Follows | Kept | Removed in both directions, and neither can follow again |
| Chat | Unaffected | No new DMs in either direction; any existing conversation is hidden from the blocker and read-only for the blocked user |
| Notified | No | No |
| Notifications | Still created (§8.2) | Never created in either direction |

Implementation: every query that returns posts, stories, users or messages goes through the same `Viewer` filter, which does `NOT EXISTS` against `blocks` (and `mutes` for feeds). Each user's block and mute ID sets are cached in Redis and invalidated on change. Cached post fragments stay viewer-agnostic; the filtering happens before rendering (§6).

### 3.6 Anonymous visitors

Logged-out users can browse public content: home and discover feeds, public profiles, post and thread pages, tags and search. They are read-only (no likes, follows, reposts, polls, chat). They only ever see `public` things (§3.3). Visitors have no settings, so **sensitive media is hidden by default** and can be revealed with the "show" button. Anonymous traffic is rate limited per IP like any other page request (§9).

### 3.7 Bans

Three kinds of ban, stored in one `bans` table (`kind`, a target, `reason`, `created_by`, optional `expires_at`, and `lifted_at` / `lifted_by`). A ban without `expires_at` is permanent, and a reason is required. Every ban and lift is written to `audit_log`.

**Account bans are the everyday tool and can be issued by mods and admins. IP bans (soft and hard) are rarely needed and only admins can issue them.**

| | Account ban | Soft IP ban | Hard IP ban |
|---|---|---|---|
| Who can issue it | Mods and admins | Admins only | Admins only |
| Target | One account | An IP address or CIDR range | An IP address or CIDR range |
| Enforced by | The app | The app (`/login`, `/register`) | nginx, before the request reaches the app |
| What it does | Revokes the account's sessions, blocks login, and view-deletes all its posts and stories | Blocks creating accounts and logging in from that IP | Blocks the IP from viewing the site at all |
| What the person sees | A ban page at login with the reason and expiry | A message that they can't log in or register from this network | A static "access denied" page (HTTP 403), no app load |
| Existing sessions | Revoked | Unaffected (use an account ban for existing accounts) | Cut off, since every request is refused |
| Typical use | Rule-breaking users | Ban evasion, spam signups | Bots, scrapers, DoS |

**Account ban**

- **Who may ban whom:** a mod can ban and unban normal users, but not other mods or admins. A mod can lift only bans that mods issued; a ban issued by an admin can only be lifted by an admin. Admins can ban anyone.
- Every post, reply and story of the account is **view-deleted** (`deleted_at` set, `delete_reason = 'account banned'`, `deleted_by` the mod or admin who banned) and tagged with `deleted_via_ban_id`. Lifting the ban (or its expiry) restores exactly the rows tagged with that ban id, and never anything that was deleted for another reason.
- **Normal users and anonymous visitors cannot find a banned account.** It is left out of user search, mention autocomplete, suggestions, follower and following lists, and none of its posts show up in search, feeds, trending or discover. A view-deleted post that still has replies under it is shown as a "[deleted]" placeholder so the thread keeps its shape.
- **Going straight to `/u/:username` always renders "This account has been banned"** for everyone except mods and admins, whatever the account's visibility levels are. Nothing else about the account (name, avatar, bio) is shown.
- **Mods and admins can find banned accounts and their deleted posts.** Search has a staff-only toggle, "Include banned accounts and deleted posts" (§5). Mods and admins who open the profile see it normally with a "banned" banner, the ban reason and the account's view-deleted content. Mods still follow the visibility levels (§3.3), so anything the account restricted to `friends` or `private` stays admin-only.
- Its reposts, likes lists and stories disappear for every viewer.
- `users.is_banned` is kept in sync as a denormalized flag, so the per-request check is cheap.
- A banned account cannot log in, so it also cannot disable or delete itself while banned.

**Soft IP ban** (admins only)

- Checked on `/login`, `/register` and `/password-reset` against `bans` (cached in Redis).
- Browsing is unaffected, because anonymous browsing is allowed.

**Hard IP ban** (admins only)

- The app renders the active hard bans into an nginx include file (`geo $banned_ip { ... }`) on a volume shared with nginx. A small watcher script in the nginx container reloads nginx when the file changes (a delay of a few seconds). nginx then answers banned addresses with a minimal static 403 before any app, database or cache work happens.
- This protects the app, not the network link: it stops application load but not a bandwidth or connection flood. For real DoS protection also use the host firewall or a CDN; the same list can feed them.
- Idea: automatically hard-ban an IP for a while after it repeatedly hits the rate limits (HTTP 429).

**Care with IP bans**

- Shared IPs (university, office, mobile carrier NAT, VPN exit nodes) can hit innocent users. IP bans should usually have an `expires_at`, and the admin UI should show how many accounts have used the address.
- For IPv6 ban the /64, not the single address.
- nginx must see the real client IP (`real_ip_header` when behind a proxy or CDN), otherwise bans hit the proxy.
- When banning an account a mod or admin can optionally flag the addresses it recently used (from `sessions.ip`) for an admin to soft-ban.

### 3.8 Account lifecycle

An account is always in one of these states:

```mermaid
stateDiagram-v2
    [*] --> Unconfirmed: register
    Unconfirmed --> Active: email confirmed
    Active --> Disabled: disable account
    Disabled --> Active: log in
    Active --> DeletionPending: delete permanently
    DeletionPending --> Active: log in and cancel
    DeletionPending --> Purged: grace period over
    Active --> Banned: account ban
    Banned --> Active: ban lifted or expired
    Purged --> [*]
```

**Email confirmation**

1. **Validation before registering.** The form checks the address on the frontend (`type="email"` plus a simple pattern, for instant feedback) and the backend checks it again and is authoritative: trim, maximum 254 characters, parse with a strict address parser (e.g. the `lettre` or `email_address` crate), lowercase the domain, and reject duplicates (`users.email` is a unique `citext`). A syntactically valid address can still be wrong, so only the confirmation email proves it.
2. **Registration** creates the account with `email_confirmed = false` and signs the user in, but an unconfirmed account is treated **exactly like an anonymous visitor**: read-only, no posting, likes, follows, chat or notifications, and every other page redirects to `/confirm-email`. It has no public profile and does not appear in search.
3. **The email** is queued on RabbitMQ and sent by the worker over SMTP. It contains a link `PUBLIC_BASE_URL/confirm-email?token=<hex>`. The token is at least 32 random bytes from the OS random generator, hex-encoded (64+ characters). Only its SHA-256 hash is stored (`email_confirmations`). Tokens have **no expiration** and are single-use. A sign-up token only works while the account's email is still the address the link was sent to (email changes are covered in §3.9).
4. **The `/confirm-email` page** shows the address and a **Resend confirmation email** button (each resend creates a new token; older ones stay valid because there is no expiry; a cooldown of `EMAIL_RESEND_COOLDOWN_SECS` and the auth rate limit prevent abuse). It also has a **Wrong address? Change email** form (my addition) which validates the new address, replaces it, invalidates links sent to the old one and sends a new email; without it a typo would lock a user out for good.
5. **The page waits for the server.** It listens for an `email.confirmed` event (pushed through Redis pub/sub to the user's `/ws` connection) and falls back to polling `GET /confirm-email/status` every 3 seconds.
6. **When the user clicks the link** (in any browser or on any device) the server sets `email_confirmed = true`, marks the token used and publishes the event. The waiting page then redirects to `/welcome/privacy`, the welcome guide where the user picks the public / friends / private options (§3.2). If the link was opened somewhere else, that page just says "Email confirmed".
7. **The welcome guide can be skipped.** Skipping goes straight to the user's own profile and keeps the safe defaults (every section `private`); the profile shows a reminder banner while everything is private.
8. For local development `REQUIRE_EMAIL_CONFIRMATION=false` confirms accounts automatically, and a mail catcher container can stand in for SMTP (§13.4). Optionally `UNCONFIRMED_ACCOUNT_TTL_DAYS` deletes accounts that never confirmed so they don't hold usernames forever (default: never).

**Disable account (reversible)**

- In `/settings/account` the user can **disable** the account (password required). It logs them out of every session and sets `users.disabled_at`.
- While disabled the account is **hidden from the site**: its profile shows "This account is not available" and everything it made (posts, replies, stories, reposts, likes lists, follows) is hidden from everyone, mods included. Admins can see its state in the admin panel.
- **Logging in again brings it back**: a successful login clears `disabled_at` and shows "Welcome back, your account is active again".
- It works by a join, not by rewriting rows (§4.2, Account state), which is why reactivation is instant. This is different from a ban, which view-deletes rows.
- Details: replies in other people's threads show as a "[not available]" placeholder if they have children, otherwise they vanish; like and repost counters are not recomputed; direct messages the user sent stay visible to the other person, who sees an "Unavailable user" and cannot message them (assumption, §15); the account is left out of search, trending, discover and mention autocomplete.

**Permanent deletion (irreversible after a grace period)**

- In `/settings/account` → **Delete account permanently**: the user re-enters the password and types their username. The dialog lists the consequences and links to **Download my data** first.
- This sets `delete_requested_at`. During the grace period (`ACCOUNT_DELETION_GRACE_DAYS`, default 30) the account behaves exactly like a disabled one and the email address stays reserved. Logging in shows "This account is scheduled for deletion on <date>" with **Cancel deletion** (restores the account) and **Log out**.
- When the grace period is over, a worker job **purges** the account: it deletes the `users` row in one transaction, recomputes the denormalized counters it affected, and writes an `audit_log` entry that contains no personal data. **Uploaded media is kept** (§7.1): `media_uploads` rows lose their `user_id` and original filename, and the files stay on disk.
- `ON DELETE CASCADE` removes the account's posts (and therefore every reply under them, **including replies written by other people**), its replies elsewhere, stories, reposts, likes, follows, blocks and mutes, sessions, settings, notifications, saved collections, post and profile revisions, and the messages it sent. The username and email become free again. Backups keep the data until they rotate out. The privacy policy should state this and that uploaded files are retained.

**Data export**

- In `/settings/account` → **Download my data** (password required). A worker builds a ZIP with JSON files for the profile, settings, posts, replies, likes, reposts, saved posts and collections, follows, blocks and mutes, stories, post and profile revisions (including old usernames and email addresses) and the messages the user sent, plus a `media/` folder with their uploaded files, including those used only in old revisions.
- When it is ready the user gets a `data_export_ready` system notification with a download link. The file is stored under `MEDIA_DIR/exports/`, served only to its owner (through `X-Accel-Redirect`) and deleted after `DATA_EXPORT_TTL_DAYS` (default 7). One export per 24 hours, one at a time, tracked in `data_exports`.

---

### 3.9 Edit history

Editing a post or profile keeps the old version. The current version stays in `posts` / `users`; the previous one is copied into a revision table.

| | Post revisions | Profile revisions |
|---|---|---|
| Covers | Text, tags, images and videos, stickers (posts and replies) | Username, display name, email, bio, avatar |
| Tables | `post_revisions`, `post_revision_media`, `post_revision_stickers` | `profile_revisions` |
| Who can see it | The owner and admins (not mods) | The owner and admins (not mods) |

- **Writing:** in one transaction, lock the row, stop if nothing changed, insert the old version, then update. This applies to admin edits too, with `edited_by` set to the admin (who also writes to `audit_log`).
- Revisions are never edited. They are removed only by `ON DELETE CASCADE` on a hard delete or account purge.
- Media used by a revision is served only to people who may see that revision (§7.1).
- **Changing username:** old usernames stay reserved for their account, so nobody else can take them. `/u/<old name>` redirects to the current profile, which keeps old mention links working. A redirect follows the same visibility, block and ban rules as the profile.
- **Changing email:** requires the password. The new address replaces the old one only after its confirmation link is clicked (`email_confirmations.purpose = 'change'`); a newer request invalidates older links. The old address gets a security notice.

---

## 4. Data model

### 4.1 ER diagram

```mermaid
erDiagram
    USERS ||--|| USER_SETTINGS : has
    USERS ||--o{ SESSIONS : has
    USERS |o--o{ MEDIA_UPLOADS : uploads
    MEDIA ||--o{ MEDIA_UPLOADS : "uploaded as"
    USERS ||--o{ PROFILE_REVISIONS : "history of"
    MEDIA |o--o{ PROFILE_REVISIONS : "old avatar"
    POSTS ||--o{ POST_REVISIONS : "history of"
    POST_REVISIONS ||--o{ POST_REVISION_MEDIA : has
    MEDIA ||--o{ POST_REVISION_MEDIA : "used in"
    POST_REVISIONS ||--o{ POST_REVISION_STICKERS : has
    STICKERS ||--o{ POST_REVISION_STICKERS : "used in"
    USERS ||--o{ POSTS : writes
    USERS ||--o{ STICKERS : creates
    USERS ||--o{ LIKES : gives
    USERS ||--o{ FOLLOWS : "follower"
    USERS ||--o{ FOLLOWS : "followee"
    USERS ||--o{ POLL_VOTES : casts
    USERS ||--o{ CONVERSATION_MEMBERS : joins
    USERS ||--o{ MESSAGES : sends
    USERS ||--o{ AUDIT_LOG : "acts in"

    USERS ||--|| USER_PRIVACY : has
    USERS ||--o{ REPOSTS : makes
    POSTS ||--o{ REPOSTS : "reposted via"
    USERS ||--o{ STORIES : posts
    STORIES }o--|| MEDIA : uses
    STORIES ||--o{ STORY_VIEWS : "seen via"
    USERS ||--o{ STORY_VIEWS : views
    USERS ||--o{ BLOCKS : "blocker"
    USERS ||--o{ BLOCKS : "blocked"
    USERS ||--o{ MUTES : "muter"
    USERS ||--o{ MUTES : "muted"
    USERS ||--o{ REPORTS : files
    POSTS ||--o{ REPORTS : "reported in"

    USERS ||--|| NOTIFICATION_SETTINGS : has
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ NOTIFICATIONS : "causes"
    POSTS ||--o{ NOTIFICATIONS : "about"
    USERS ||--o{ ANNOUNCEMENTS : writes

    USERS ||--o{ EMAIL_CONFIRMATIONS : "confirms with"
    USERS ||--o{ DATA_EXPORTS : requests
    USERS ||--o{ SAVED_COLLECTIONS : owns
    USERS ||--o{ SAVED_POSTS : saves
    POSTS ||--o{ SAVED_POSTS : "saved as"
    SAVED_COLLECTIONS |o--o{ SAVED_POSTS : groups

    POSTS ||--o{ POST_MENTIONS : mentions
    USERS ||--o{ POST_MENTIONS : "mentioned in"
    USERS ||--o{ BANS : issues
    USERS ||--o{ BANS : "target of"
    BANS ||--o{ POSTS : hid
    BANS ||--o{ STORIES : hid

    POSTS ||--o{ POSTS : "parent of"
    POSTS ||--o{ LIKES : receives
    POSTS ||--o{ POST_MEDIA : has
    MEDIA ||--o{ POST_MEDIA : "attached via"
    POSTS ||--o{ POST_STICKERS : has
    STICKERS ||--o{ POST_STICKERS : "used in"
    STICKERS }o--|| MEDIA : "image is"
    POSTS ||--o{ POST_TAGS : has
    TAGS ||--o{ POST_TAGS : "applied via"
    POSTS ||--o| POLLS : "may be"
    POLLS ||--o{ POLL_OPTIONS : has
    POLL_OPTIONS ||--o{ POLL_VOTES : receives

    CONVERSATIONS ||--o{ CONVERSATION_MEMBERS : has
    CONVERSATIONS ||--o{ MESSAGES : contains
    MESSAGES }o--o| MEDIA : "may attach"
    MESSAGES }o--o| STICKERS : "may use"

    USERS {
        bigint id PK
        citext username UK
        text display_name
        citext email UK
        text password_hash
        text bio
        bigint avatar_media_id FK
        user_role role "user | mod | admin"
        bool is_banned "synced from bans"
        bool email_confirmed
        timestamptz disabled_at "NULL = not disabled"
        timestamptz delete_requested_at "starts the grace period"
        int follower_count
        int following_count
        timestamptz created_at
    }
    USER_SETTINGS {
        bigint user_id PK, FK
        bool hide_sensitive
        text dm_policy
        text language
        text theme
        bool hide_typing_indicator "hides mine and theirs in my chats"
        text mention_policy "everyone | friends | nobody"
        jsonb extra
    }
    USER_PRIVACY {
        bigint user_id PK, FK
        visibility_level posts_visibility "public | friends | private"
        visibility_level likes_visibility
        visibility_level follows_visibility
        visibility_level reposts_visibility
        visibility_level stories_visibility
        bool require_follow_approval
        bool privacy_onboarded "false until the welcome page is submitted"
    }
    SESSIONS {
        bytea token_hash PK
        bigint user_id FK
        timestamptz expires_at
        inet ip
        text user_agent
    }
    MEDIA {
        bigint id PK
        media_kind kind "image | video"
        text mime
        text storage_key UK "filename, from the sha256"
        text thumbnail_key
        bigint size_bytes
        int width
        int height
        int duration_ms
        bytea sha256 "of the stored file, indexed"
        sensitivity_state sensitivity "pending | safe | sensitive | blocked"
        jsonb moderation_labels
        text moderation_model
        text description "AI caption, searchable"
        tsvector description_tsv
        vector description_embedding
        timestamptz processed_at
        timestamptz created_at
        timestamptz removed_at "file removed by an admin"
        bigint removed_by FK
        text remove_reason
    }
    POSTS {
        bigint id PK
        bigint author_id FK
        bigint parent_id FK "NULL = thread start"
        bigint root_id FK "thread root, set by trigger"
        int depth
        text body
        text body_html "sanitized render"
        visibility_level visibility "thread starts only, replies follow the root"
        int like_count
        int reply_count
        int repost_count
        timestamptz created_at
        timestamptz edited_at
        timestamptz deleted_at "view-delete marker"
        bigint deleted_by FK
        text delete_reason
        bigint deleted_via_ban_id FK "set when an account ban hid it"
        sensitivity_state sensitivity "worst of text and media verdicts"
        jsonb moderation_labels "raw LLM output"
        text moderation_model
        timestamptz moderation_checked_at
        tsvector search_tsv
    }
    POST_MEDIA {
        bigint post_id PK, FK
        smallint position PK "display order"
        bigint media_id FK
    }
    MEDIA_UPLOADS {
        bigint id PK
        bigint media_id FK
        bigint user_id FK "NULL after account purge"
        bytea source_sha256 "of the bytes as uploaded, indexed"
        text original_filename
        timestamptz created_at
    }
    POST_REVISIONS {
        bigint id PK
        bigint post_id FK
        text body "before the edit"
        text_array tags
        bigint edited_by FK
        timestamptz replaced_at
    }
    POST_REVISION_MEDIA {
        bigint revision_id PK, FK
        smallint position PK
        bigint media_id FK
    }
    POST_REVISION_STICKERS {
        bigint revision_id PK, FK
        smallint position PK
        bigint sticker_id FK
    }
    PROFILE_REVISIONS {
        bigint id PK
        bigint user_id FK
        citext username "before the edit, indexed"
        text display_name
        citext email
        text bio
        bigint avatar_media_id FK
        bigint edited_by FK
        timestamptz replaced_at
    }
    STICKERS {
        bigint id PK
        bigint owner_id FK "NULL = built-in"
        text name
        bigint media_id FK
    }
    POST_STICKERS {
        bigint post_id PK, FK
        bigint sticker_id PK, FK
        smallint position PK
    }
    TAGS {
        bigint id PK
        citext name UK
    }
    POST_TAGS {
        bigint post_id PK, FK
        bigint tag_id PK, FK
    }
    POLLS {
        bigint post_id PK, FK
        bool allow_multiple
        timestamptz closes_at
    }
    POLL_OPTIONS {
        bigint id PK
        bigint poll_id FK
        text label
        smallint position
        int vote_count
    }
    POLL_VOTES {
        bigint option_id PK, FK
        bigint user_id PK, FK
        bigint poll_id FK
    }
    LIKES {
        bigint user_id PK, FK
        bigint post_id PK, FK
        timestamptz created_at
    }
    FOLLOWS {
        bigint follower_id PK, FK
        bigint followee_id PK, FK
        follow_status status "pending | accepted"
        timestamptz created_at
    }
    REPOSTS {
        bigint user_id PK, FK
        bigint post_id PK, FK
        timestamptz created_at
    }
    STORIES {
        bigint id PK
        bigint author_id FK
        bigint media_id FK
        text caption
        timestamptz created_at
        timestamptz expires_at "created_at plus 24h"
        timestamptz deleted_at "view-delete marker"
        bigint deleted_by FK
        bigint deleted_via_ban_id FK "set when an account ban hid it"
        visibility_level visibility "can only narrow stories_visibility"
    }
    STORY_VIEWS {
        bigint story_id PK, FK
        bigint viewer_id PK, FK
        timestamptz viewed_at
    }
    BLOCKS {
        bigint blocker_id PK, FK
        bigint blocked_id PK, FK
        timestamptz created_at
    }
    MUTES {
        bigint muter_id PK, FK
        bigint muted_id PK, FK
        timestamptz created_at
    }
    REPORTS {
        bigint id PK
        bigint reporter_id FK
        bigint post_id FK
        text reason
        text details
        report_status status "open | resolved | dismissed"
        bigint resolved_by FK
        timestamptz resolved_at
        timestamptz created_at
    }
    CONVERSATIONS {
        bigint id PK
        conversation_kind kind "direct | group"
        text title
        text direct_key UK "prevents duplicate 1:1 chats"
        bigint created_by FK
    }
    CONVERSATION_MEMBERS {
        bigint conversation_id PK, FK
        bigint user_id PK, FK
        bigint last_read_message_id "read receipts"
        bool muted
    }
    MESSAGES {
        bigint id PK
        bigint conversation_id FK
        bigint sender_id FK
        text body
        bigint media_id FK
        bigint sticker_id FK
        timestamptz created_at
        timestamptz deleted_at
    }
    AUDIT_LOG {
        bigint id PK
        bigint actor_id FK
        text action
        text target_type
        bigint target_id
        text reason
        jsonb meta
        timestamptz created_at
    }
    NOTIFICATIONS {
        bigint id PK
        bigint recipient_id FK
        notification_kind kind "follow_request | post_comment | system | ..."
        bigint actor_id FK "NULL for system notices"
        bigint post_id FK "NULL when not about a post"
        text group_key "collapses repeated events"
        int count "events in this group"
        jsonb data "title, body, link"
        timestamptz created_at "latest activity"
        timestamptz read_at
    }
    NOTIFICATION_SETTINGS {
        bigint user_id PK, FK
        bool post_comments
        bool comment_replies
        bool follow_requests
        bool follow_accepted
        bool new_followers
        bool mentions
        bool reposts
        bool likes
        bool poll_results
        timestamptz announcements_seen_at
    }
    ANNOUNCEMENTS {
        bigint id PK
        bigint created_by FK
        text title
        text body
        timestamptz created_at
        timestamptz expires_at
    }
    POST_MENTIONS {
        bigint post_id PK, FK
        bigint mentioned_user_id PK, FK
    }
    EMAIL_CONFIRMATIONS {
        bytea token_hash PK "sha256 of the token"
        bigint user_id FK
        citext email "address the link was sent to"
        email_purpose purpose "signup | change"
        timestamptz created_at
        timestamptz used_at
        timestamptz invalidated_at "set when the email changes"
    }
    DATA_EXPORTS {
        bigint id PK
        bigint user_id FK
        export_status status "pending | ready | failed | expired"
        text file_key
        timestamptz created_at
        timestamptz ready_at
        timestamptz expires_at
    }
    SAVED_COLLECTIONS {
        bigint id PK
        bigint owner_id FK
        text name "unique per owner"
        timestamptz created_at
    }
    SAVED_POSTS {
        bigint user_id PK, FK
        bigint post_id PK, FK
        bigint collection_id FK "NULL = default collection *"
        timestamptz created_at
    }
    BANS {
        bigint id PK
        ban_kind kind "account | ip_soft | ip_hard"
        bigint user_id FK "set for account bans"
        cidr network "set for IP bans"
        text reason
        bigint created_by FK
        timestamptz created_at
        timestamptz expires_at "NULL = permanent"
        timestamptz lifted_at
        bigint lifted_by FK
    }
```

The full DDL (types, constraints, indexes, thread trigger, `public_posts` view) is in [`schema.sql`](schema.sql). **Note:** `schema.sql` still describes the first version of the model. The tables and columns added in this revision (`user_privacy`, `reposts`, `stories`, `story_views`, `blocks`, `mutes`, `reports`, `notifications`, `notification_settings`, `announcements`, the `visibility_level` and `follow_status` enums, `follows.status`, `posts.visibility` and `stories.visibility`, `posts.deleted_via_ban_id` and `stories.deleted_via_ban_id`, `post_mentions`, `bans` (with a `ban_kind` enum), `users.is_banned` (replacing `is_suspended`), the `posts` moderation fields, `user_settings.hide_typing_indicator`, `user_settings.mention_policy`, `email_confirmations`, `data_exports` (with an `export_status` enum), `saved_collections`, `saved_posts`, `media_uploads`, `post_revisions`, `post_revision_media`, `post_revision_stickers`, `profile_revisions`, `email_confirmations.purpose`, the `media` removal columns, dropping `media.owner_id`, the new `post_media` key, `users.email_confirmed`, `users.disabled_at` and `users.delete_requested_at`) have to be added to it. Its `posts.body_md` becomes `posts.body`.

### 4.2 Modeling notes

- **Multiple attachments**: a post holds up to `MAX_MEDIA_PER_POST` (default 10) images and videos in any mix, ordered by `post_media.position`. The key is `(post_id, position)`, so the same file may appear twice. Each file is uploaded separately and then attached by ID; the server only accepts media the author has a `media_uploads` row for.
- **Media and uploads**: `media` is the stored file and its processing results; `media_uploads` records who uploaded it, when and under which name. Foreign keys to `media` use `ON DELETE RESTRICT`.
- **Revisions**: full copies, not diffs (§3.9). `edited_by` is `ON DELETE SET NULL`.

- **Post text**: plain text with simple inline marks (`*bold*`, `_italic_` and similar), not Markdown. The source is stored in `posts.body` and the sanitized render in `posts.body_html`. Announcements use the same format.
- **Saved posts**: private to their owner. A `saved_posts` row is unique per user and post, so a saved post sits in one collection. `collection_id IS NULL` means the default collection `*`; deleting a collection moves its posts there (`ON DELETE SET NULL`). Saved posts go through the visibility predicate when listed.
- **Account state**: queries join on `users` and hide everything from accounts with `disabled_at` or `delete_requested_at` set (§3.8).
- **Threads**: every post has `parent_id` (NULL for a thread start). `root_id` and `depth` are filled by a trigger, so loading a whole thread is one query: `WHERE root_id = $1 ORDER BY created_at`, then build the tree in Rust. No recursive CTE per request. A `depth <= 50` check stops pathological chains.
- **Hidden content descriptions**: stored in `media.description`. The template renders it both as the `alt` attribute and as a visually-hidden element next to the media (readable by crawlers, screen readers and inspect-element).
- **Tags**: stored normalized (`tags` + `post_tags`). The UI turns `#something␣` into a chip with an `[x]` and sends the final tag list as form fields; the server re-parses and validates, so the client is never trusted.
- **Polls**: a poll is a post with a `polls` row. `poll_options.vote_count` is a denormalized counter updated in the vote transaction.
- **Counters** (`like_count`, `reply_count`, `repost_count`, `follower_count`, `following_count`, `vote_count`) are denormalized for fast reads and updated in the same transaction as the row they count. Follower counters count `accepted` follows only.
- **Read receipts**: one `last_read_message_id` per member, not a row per message.
- **Typing indicators** are never stored; they're ephemeral WebSocket events fanned out over Redis pub/sub and throttled.
- **Emojis** are stored as plain Unicode. `:joy:` autocomplete is frontend-only and inserts the Unicode character, so the DB and search need nothing special.
- **Stickers** are `media` rows wrapped by `stickers`, allowed in posts (`post_stickers`) and chat (`messages.sticker_id`).
- **IDs** are `BIGINT` identity columns (small indexes, keyset pagination). If you later want non-enumerable public IDs, add a separate `public_id` column rather than switching primary keys.
- **Privacy**: `user_privacy` is a 1:1 table (one row per user, created at registration in the same transaction; every section starts as `private` until the welcome page is submitted). It is read on almost every request, so it is cached in `moka`/Redis and invalidated on change. Adding a section = new `visibility_level` column, backfilled with the strictest existing level (§3.2).
- **Per-post visibility**: `posts.visibility` (default `public`) holds the author's choice for a **thread-start** post and is `NULL` on replies (a `CHECK` enforces that `visibility` is set exactly when `parent_id IS NULL`). The effective level of a thread-start post is `stricter(user_privacy.posts_visibility of its author, posts.visibility)`. A reply uses its root's effective level (a join through `root_id`), so it can't be changed per reply and follows the root automatically. Both are computed at read time, so an account-setting or root change needs no row rewrites. Queries for anonymous visitors, discover and trending filter on `visibility = 'public'` joined to the cached account level; if that join ever becomes a bottleneck, denormalize an `effective_visibility` column and recompute it in a background job when the account setting changes.
- **Follows** carry a `status` (`pending` | `accepted`). A decline or a cancelled request deletes the row. **Friends** are never stored; they are the self-join of two `accepted` rows.
- **Reposts**: a plain `(user_id, post_id)` row, no quote text. Reposts show up in feeds as "X reposted" and in the reposter's profile according to `reposts_visibility`. Only posts whose effective visibility is `public` can be reposted, because a repost would otherwise expose them outside the author's rules. If the original is later restricted, the repost disappears for viewers who can no longer see the original.
- **Stories**: media-only (plus optional caption) posts that expire. `expires_at = created_at + 24h`; readers filter on `expires_at > now()`, and expired stories are hidden but kept, along with their media. Stories go through the same media pipeline as posts, carry the same `deleted_at` view-delete marker, and `story_views` records who has seen each one. Each story has its own `visibility` (default `public`) that can only narrow `user_privacy.stories_visibility`.
- **Mentions**: `@username` (same pattern as usernames, `[A-Za-z0-9_]{3,32}`) in a post or reply. On write the server extracts mentions from `body`, resolves them to existing users, stores them in `post_mentions` (unique per post and user) and renders them as profile links before sanitizing. At most `MAX_MENTIONS_PER_POST` (default 10) count. A mention notifies the user only if they can view the post, have not blocked the author, and their `mention_policy` (`everyone | friends | nobody`, default `everyone`, in `user_settings`) allows the author; the link is rendered either way. Editing a post only notifies for newly added mentions. The composer autocompletes `@` (friends and followees first) through an endpoint that applies blocks and is rate limited, like the `:emoji:` autocomplete.
- **Bans**: one `bans` table for all three kinds (§3.7) with `CHECK` that exactly one of `user_id` / `network` is set (`user_id` for account bans, `network` of type `cidr` for IP bans). Posts and stories hidden by an account ban carry `deleted_via_ban_id`, so lifting the ban restores exactly those rows.
- **Notifications**: one row per recipient and event, with `kind`, optional `actor_id` / `post_id`, a `data` JSON for display text, `read_at`, and a `group_key` + `count` for grouping. A partial unique index on `(recipient_id, group_key) WHERE read_at IS NULL AND group_key IS NOT NULL` makes the grouping an upsert. A partial index on `(recipient_id) WHERE read_at IS NULL` serves the unread counter. Chat is not stored here (§8.1). Site-wide updates live once in `announcements`.
- **Blocks and mutes**: two small edge tables with composite primary keys and `CHECK (a <> b)`. Block is symmetric in effect but stored once, as `(blocker_id, blocked_id)`.
- **Reports**: one row per `(reporter_id, post_id)` (unique), with `status` `open | resolved | dismissed`. Resolving can trigger a view-delete; both are written to `audit_log`.
- **AI sensitivity flags**: `posts.sensitivity` is the worst verdict across the post's text (LLM text check) and its attached media (`media.sensitivity`), recomputed by the worker whenever a check finishes. `moderation_labels` keeps the raw labels/scores, and `moderation_model` + `moderation_checked_at` record which model decided and when, so verdicts can be re-run after a model change. `sensitive` posts are blurred for users with `hide_sensitive` on; `blocked` posts are withheld from everyone except the owner, mods and admins until reviewed. `sensitive` and `blocked` posts appear in the mod queue next to user reports. Media (and therefore stories and chat media) carries the same fields.

### 4.3 Feeds

| Feed | Query strategy |
|---|---|
| Following | Fan-out **on read**: `posts WHERE author_id IN (accepted followees) ORDER BY id DESC`, keyset pagination. Cache the ID list in Redis for a few seconds. Includes reposts made by followees. |
| Friends | Same as Following, restricted to mutual follows: join `follows` to itself (`a.follower_id = $viewer AND b.followee_id = $viewer AND a.followee_id = b.follower_id AND both accepted`) and take posts by those authors. Only friends' posts, no discover mixing. |
| Discover | Score = likes and replies with time decay, computed by a periodic job into a Redis sorted set. |
| FYP | Later. Start by blending Following + Discover; add personalization once you have engagement data. |

Fan-out on write (precomputed timelines) only becomes worthwhile when accounts have huge follower counts.

Every feed applies the visibility predicate from §3.3 (effective post visibility, `reposts_visibility`) and the viewer's blocks and mutes. A follower who is not a friend therefore only sees `public` posts in the Following feed. Stories are not part of the feeds; they appear in a story tray built from followees with an unexpired story, minus blocked and muted accounts, and only including stories whose effective visibility (account level and per-story level, §3.2) allows that viewer.

**Discover vs Trending.** They answer different questions, so they are separate pages:

- **Discover** is for exploring: suggested accounts, tags and posts you might like. Personalized when logged in (based on who and which tags you follow), and a generic public mix for anonymous visitors.
- **Trending** is "what is blowing up right now" and is the **same for everyone**, which makes it cheap to cache and a good landing page for anonymous visitors. Tabs: **Posts** and **Tags**, with a window selector (last hour / today / this week).

How Trending is computed (a periodic worker job, switchable with `FEATURE_TRENDING_JOB`):

1. Candidates: posts with effective visibility `public`, not view-deleted, not `blocked` by the AI filter.
2. Score: engagement by **distinct users** (likes, reposts, replies, weighted) divided by an age decay, e.g. `engagement / (age_hours + 2)^1.5`.
3. Tags: number of distinct *authors* using the tag in the window compared with the previous window, with a minimum number of distinct authors so one person spamming a tag cannot trend it. An admin-managed banlist can exclude tags.
4. The result is written to Redis sorted sets (e.g. `trending:posts:24h`, `trending:tags:1h`). Per-viewer filtering (blocks, mutes, sensitive-media blur) happens when the list is rendered, never inside the stored result.

---

## 5. Search

1. **Keyword**: `posts.search_tsv` (post text) and `media.description_tsv` (AI captions) with GIN indexes, plus tag matching. Uses the `simple` text-search config so it works for any language; switch to per-language configs if you want stemming.
2. **Semantic**: the worker embeds each caption with an Ollama embedding model (e.g. `nomic-embed-text`, 768-dim, matches `VECTOR(768)`), stored in `media.description_embedding` with an HNSW index. At query time embed the query and merge the top results with keyword results.
3. **CLIP note**: Ollama doesn't serve CLIP-style image-text embeddings well. "VLM caption → text embedding" works fully inside Ollama. True CLIP can be added later in the worker via ONNX (`ort` crate) if caption search isn't good enough.
4. **Videos**: ffmpeg extracts a handful of keyframes; caption those and join the captions.
5. **Who may see a result**: search results go through the same visibility predicate, blocks and mutes as feeds (§3.3, §3.5). Hidden posts, and posts from blocked accounts, are filtered out of results, including the captions and tags derived from them.

---

## 6. Caching

| Layer | What | TTL |
|---|---|---|
| nginx `proxy_cache` | `/static/*` | 1 h |
| nginx `proxy_cache` (anonymous only, **planned**, not in `nginx.conf` yet) | public pages for requests with no session cookie, keyed by URL; bypassed whenever a session cookie is present | 15 s |
| `moka` (in-process, L1) | hot user cards, rendered post fragments, role/settings lookups | 5-30 s |
| Redis (shared, L2) | feed ID lists, counters, discover and trending sets, unread notification counters, block/mute ID sets, rate-limit state, session lookups | seconds to minutes |
| Postgres | source of truth | n/a |

Rules: cache **post fragments** keyed by `(post_id, edited_at)` and apply per-viewer concerns (sensitive-media blur, view-delete visibility) at render time, not inside the cached fragment. Invalidate on edit/delete by deleting the key and publishing an invalidation on Redis pub/sub so every replica drops its L1 copy.

---

## 7. Media upload and moderation pipeline

```mermaid
sequenceDiagram
    participant U as Browser
    participant A as app (web)
    participant Q as RabbitMQ
    participant W as worker
    participant O as Ollama
    participant D as Postgres

    U->>A: POST /upload (image/video)
    A->>A: validate magic bytes and size, hash, check for duplicate, strip EXIF
    A->>D: INSERT media (sensitivity = pending) and media_uploads
    A->>Q: publish media.process {media_id}
    A-->>U: post created, media shown as processing
    Q->>W: media.process
    W->>W: thumbnail, and for video ffmpeg keyframes
    W->>W: NSFW classifier on image / frames
    W->>O: caption (vision model)
    W->>O: embed caption
    W->>D: UPDATE media (sensitivity, labels, description, embedding)
```

- The diagram shows a new file. A duplicate (§7.1) only adds a `media_uploads` row and queues no job.
- **Pending media is hidden from everyone but its uploaders** until classified. No window where unmoderated content is publicly visible.
- **Hide-for-users-who-enabled-it**: if `user_settings.hide_sensitive` is true and `media.sensitivity = 'sensitive'`, the server renders a placeholder with a "show" button (HTMX swap) and **does not send the bytes**. `/media/<filename>` is the enforcement point: the app authorizes, then replies with `X-Accel-Redirect` so nginx streams the file.
- **Classifier choice**: a general vision LLM is a weak and slow NSFW detector. Use a dedicated lightweight NSFW image classifier (ONNX via the `ort` crate or a small sidecar) for the decision, and use the Ollama vision model for captions and as a second opinion on borderline scores. Check the current model options in the Ollama library when you pick; the compose file defaults to `moondream` + `nomic-embed-text` as a starting point.
- **Videos**: classify N keyframes (e.g. 1 per 2 s, capped); sensitive if any frame crosses the threshold. Transcoding to H.264/MP4 on upload is a maybe (§15); for now videos are stored as uploaded.
- **Upload limits** (global, set in `.env`, §13.2): videos up to **50 MB and 10 minutes**, images up to **50 MB**. The app rejects larger or longer files with an error message (duration is checked with `ffprobe` before accepting), and `client_max_body_size` in `nginx.conf` (currently `100m`) must match the larger size limit.
- **Heavy steps are flag-gated** (§13.3): the AI moderation, video analysis, captioning and embedding steps can each be switched off. With moderation off, the worker marks content `safe` with `moderation_model = 'disabled'` so it can be re-checked later.
- **Text and post-level flags**: the worker also runs the post text through an Ollama LLM check. The result is combined with the media verdicts into `posts.sensitivity` and stored with its raw labels, model name and timestamp (§4.2). Text-only posts are visible immediately and get their verdict within seconds; posts with media stay hidden from everyone but the author until their media is classified.
- **Flag handling**: `sensitive` posts are blurred for users with `hide_sensitive` on (and for anonymous visitors). `sensitive` and `blocked` posts are queued for mods, together with user reports. A mod resolving a report can view-delete the post, and both actions are written to `audit_log`.

---

### 7.1 Storage, duplicates and retention

**File names and URLs.** A file is named after the SHA-256 of its stored bytes, `<sha256>.<ext>`, and downloaded from `/media/<sha256>.<ext>`. The extension comes from the detected type, never from the uploaded name.

**Duplicates** (`MEDIA_DEDUP`, default `true`):

1. Hash the upload while receiving it.
2. Look the hash up in `media.sha256` (someone re-uploading a downloaded file) and in `media_uploads.source_sha256` (someone uploading the same original, which differs from the stored file after EXIF stripping).
3. On a match, add a `media_uploads` row and reuse the media: nothing new is stored or processed, and it keeps its moderation verdict, caption and embedding.
4. Otherwise store and process it as new. A transaction-level advisory lock on the hash stops two simultaneous uploads from creating two rows.

The cost is small: one hash per upload and two indexed lookups, not a comparison against every post. Only byte-identical files match; a screenshot or re-compressed copy counts as new.

With `MEDIA_DEDUP=false`, every upload gets its own `media` row and file, named `<sha256>-<media id>.<ext>` so names stay unique. Changing the flag affects new uploads only.

**Access.** One file can be used in many places, so `/media/` serves it if the viewer uploaded it or can see **at least one** thing that uses it (post, revision, story, message, avatar, sticker). Otherwise it returns 404, so knowing a hash grants nothing.

**Retention.** Media rows and files are never deleted automatically: not on edit, post or story deletion, story expiry, hard delete or account purge. An admin can recover an old image through revisions or `media_uploads`. (Generated data export ZIPs are not uploads and still expire.)

**Manual removal** (admins only, e.g. illegal content or an erasure request): deletes the file and thumbnail, sets `removed_at`, `removed_by` and `remove_reason`, and writes to `audit_log`. Every place using it shows "media removed", and uploading the same bytes again is rejected. An orphan cleanup job is a maybe (§16).

---

## 8. Chat and notifications

### 8.1 Chat

- WebSocket at `/ws` (nginx upgrades it, 1 h read timeout).
- **Send**: validate membership → `INSERT messages` → publish on Redis channel `conv:{id}` → every replica forwards to its connected members.
- **Read receipt**: client reports the last visible message → `UPDATE conversation_members.last_read_message_id` → publish.
- **Typing**: client event (throttled ~1/3 s) → Redis pub/sub only. If any member of a conversation has `hide_typing_indicator` on, typing events are suppressed in that conversation both ways: their own indicator is not sent, and they do not receive the others'. In a 1:1 chat that means neither side sees an indicator. In a group, only the members who turned it on are affected.
- **Offline users** get messages on next load via `messages (conversation_id, id DESC)` keyset pagination.
- Media and stickers in chat go through the same upload and moderation pipeline as posts.
- **Blocks and DM policy**: a message is accepted only if neither side has blocked the other and the recipient's `dm_policy` allows the sender (§3.5).
- **Unread badge**: the number next to the chat icon in the topbar comes from `conversation_members.last_read_message_id` compared with the latest message. It counts unread *conversations* (muted ones excluded, capped at 99+). **Chat never writes to `notifications`**, so a flood of messages cannot bury anything else.

### 8.2 Notifications

The topbar has a bell icon that opens a popup with tabs **All | Requests | Replies | System**; `/notifications` shows the full list. Chat has its own icon and badge (§8.1) and is deliberately not part of this list: an influencer who gets bombarded with DMs still sees every reply and request.

| Kind | When it is created | Controlled by | Notes |
|---|---|---|---|
| `follow_request` | Someone asks to follow you (approval on) | `follow_requests` | Accept / decline inline; the row disappears once handled |
| `follow_accepted` | Your follow request was accepted | `follow_accepted` | |
| `new_follower` | Someone follows you (approval off) | `new_followers` | Shows a "follow back to become friends" shortcut |
| `post_comment` | Someone replied directly to your thread-start post | `post_comments` | Grouped per post |
| `comment_reply` | Someone replied to one of **your replies** | `comment_replies` | Grouped per comment |
| `mention` | Someone wrote `@yourusername` in a post or reply you are allowed to see | `mentions` | Only for new mentions (an edit does not re-notify), see §4.2 |
| `repost` * | Someone reposted your post | `reposts` (default off) | Grouped per post |
| `like` * | Someone liked your post | `likes` (default off) | Grouped per post |
| `poll_closed` * | A poll you created or voted in closed | `poll_results` | |
| `system` | Moderation and site messages (below) | cannot be turned off | Pinned at the top |

\* Proposed additions that were not in your original list; drop any you don't want.

`friend requests` in the popup are the `follow_request` rows. Because friends are mutual follows (§3.4), a "friend request" is a follow request on an account with approval on, and the friendship exists once both directions are accepted.

**System notices** (`system`, never suppressible): content removed by a mod (with the reason and a link to the rules), post marked sensitive by the AI filter, outcome of a report you filed, warning, account banned (also shown on the ban page at login), ban lifted, role changed, security events (password changed, login from a new device), media rejected (too long / too large), terms of service updates. A banned account is blocked from the site and is shown the ban reason and expiry on a ban page at login (§3.7).

**Site updates** are stored once in `announcements` and merged into every user's list at read time (`announcements_seen_at` tracks what they've seen), instead of copying one row to every user.

**How it avoids drowning the user:**

1. **Chat is separate** (§8.1).
2. **Grouping**: high-volume kinds collapse into one row per target, e.g. "Alice and 212 others replied to your post". Implemented as an upsert on `(recipient_id, group_key)` for unread rows, bumping `count` and `created_at`.
3. **Per-type settings** (§8.3). A disabled type is never created, rather than created and hidden.
4. **System notices are pinned** and are never grouped, limited or disabled.
5. **Retention**: read notifications are purged after `NOTIFICATION_RETENTION_DAYS` (§13.3 / .env), and the list is capped per user.
6. **Paged** popup (latest 20, "see all" opens `/notifications`).

**Delivery:** a notification row is written by the app in the same transaction as the event that causes it (reply, follow request, ...), so there is no extra queue to fail. The unread count is a Redis counter (rebuilt from Postgres on a miss) and is pushed to the browser as a `notification.count` event over `/ws`; without a WebSocket the bell falls back to polling every 60 s.

**Rules:** no notification is created for your own actions or for actions by an account that has blocked you or that you blocked. Notifications from muted accounts are still created (§3.5, mute only affects feeds, discover, search and stories). When a notification is rendered it goes through the visibility predicate (§3.3); if you can no longer see the post it points to, it shows "content no longer available".

### 8.3 Notification settings

`/settings/notifications`, stored in `notification_settings` (one row per user):

| Setting | Default |
|---|:--:|
| Comments on your posts (`post_comments`) | on |
| Replies to your comments (`comment_replies`) | on |
| Friend / follow requests (`follow_requests`) | on |
| Your follow request was accepted (`follow_accepted`) | on |
| New followers (`new_followers`) | on |
| Mentions (`mentions`) | on |
| Reposts of your posts (`reposts`) * | off |
| Likes on your posts (`likes`) * | off |
| Poll results (`poll_results`) * | on |

\* proposed. System notices have no toggle. Ideas for later, not planned: quiet hours and a daily digest.

---

## 9. Rate limiting

Two layers:

1. **nginx** (`limit_req`, per IP), configured in [`nginx.conf`](nginx.conf):
   - pages: **5 r/s**, burst 20 (stricter) (tighter limit)
   - media/static: **100 r/s**, burst 300 (you'd have to spam very hard) (very lenient)
   - login/register: **5 r/min**, burst 5
2. **App-level, per user/session** (Redis counters, e.g. `governor`-style): posting, liking, following, DMs and uploads. IP limits alone punish shared networks and don't stop one logged-in account.

Hard IP bans (§3.7) sit in front of both layers: nginx refuses banned addresses with a static 403 before any limiter or app work. Anonymous visitors are covered by the same per-IP limits as everyone else. Their cached responses (§6) mostly never reach the app, so the limits mainly protect uncached and logged-in traffic.

---

## 10. Pages and routes

### 10.1 Pages

| Area | Pages |
|---|---|
| Public (no login needed) | `/` (logged out: Discover), `/discover`, `/trending`, `/search?q=`, `/tag/:name`, `/p/:id` post + full thread, `/u/:username` profile (what the visibility levels allow) |
| Auth | `/login`, `/register`, `/welcome/privacy` (presets + per-section visibility, shown right after registration) |
| History | `/p/:id/history` (post revisions), `/settings/history` (profile revisions); owner and admins |
| Saved | `/saved` (private: "All" tab, collections and the default `*`) |
| Posts | compose (plain text with inline marks, media, stickers, poll, tags, `@mention` autocomplete, **visibility selector on thread starts**; replies inherit the root's visibility), repost, report |
| Stories | story tray, `/stories/:username`, create story (with visibility selector) |
| Feeds | `/following` (logged-in home), `/friends` (mutual follows only), `/fyp` (later), `/discover`, `/trending` |
| Notifications | topbar bell popup, `/notifications` |
| Account | `/settings/account` (username, email, disable, delete, data export), `/settings` (profile edit, hide sensitive, DM policy, mention policy, theme, hide typing indicator), `/settings/privacy` (section visibility levels, follow approval), `/settings/notifications`, `/follow-requests`, `/blocked` (blocks and mutes), `/stickers` (create/manage) |
| Chat | `/chat`, `/chat/:id`, `/ws` |
| Mod | view-delete / restore on any post or story; report queue and AI-flagged posts |
| Admin | `/admin` dashboard, `/admin/users/:id` (edit anything, role, ban, follow list), `/admin/bans` (create, list and lift account / soft IP / hard IP bans), `/admin/posts/:id` (extra info, hard delete), audit log, announcements, `/admin/media` (find uploads, remove files) |

### 10.2 Topbar

**Logged out**

```
[ Login ] [ Register ]                              [ Search ]  Trending  Discover
```

**Logged in**

```
[ (avatar) Name ]   Following  Friends  FYP  Trending  Discover        [ Search ] [ + Post ] [ 🔔 3 ] [ 💬 2 ] [ ☰ ]
```

- **Left:** the account button (avatar and display name) goes to your own profile. Next to it the feed links: Following, Friends, FYP, Trending, Discover. FYP stays hidden until it exists.
- **Right (logged in):** search, a "+ Post" button, the notification bell with its unread count (§8.2), the chat icon with its own unread badge (§8.1), and a menu (☰).
- **Menu:** Settings, Privacy, Notifications settings, Blocked / muted, Stickers, **Mod queue** (mods and admins), **Admin panel** (admins), Log out.
- **Logged out:** Login / Register on the left, Discover and Trending on the right, search next to them. Only what an anonymous visitor can use is shown.
- **Small screens:** the feed links collapse into a horizontally scrollable second row; bell, chat and "+ Post" stay in the bar and the rest moves into the menu.
- The topbar is rendered server-side per viewer. It contains only counters, so it never goes into a shared cache (anonymous pages get an anonymous topbar, §6).

---

## 11. Enterprise-grade checklist

- **Auth**: argon2id, opaque session cookies (store only a hash), `HttpOnly; Secure; SameSite=Lax`, CSRF tokens on all forms, session rotation on login.
- **Input**: post text is plain text with simple inline marks (§4.2): HTML is escaped first, then marks, links and mentions are rendered and the result is sanitized with `ammonia`; strict CSP; parameterized queries only (sqlx).
- **Uploads**: verify magic bytes (not the extension), re-encode images and strip EXIF, enforce the size/duration caps from `.env` (§13.2), file names derived from the content hash (§7.1), never serve from a user-controlled path.
- **Ops**: structured logs (`tracing`), `/healthz`, Prometheus metrics, Postgres backups (nightly `pg_dump` + WAL archiving), migrations via `sqlx migrate`.
- **Visibility tests**: privacy is the easiest thing to leak by accident, so keep an automated test matrix of viewer type (owner, admin, friend, follower who is not a friend, other user, mod, anonymous, blocked) × level (public / friends / private) × account setting vs per-post setting, run against every endpoint that returns posts, likes, follows, reposts, stories or notifications.
- **Bans**: the account-ban flag is checked on every authenticated request (cached `users.is_banned`), soft IP bans on `/login`, `/register` and `/password-reset`, and hard IP bans in nginx. All of them depend on seeing the real client IP, so test them behind whatever proxy or CDN production uses.
- **Secrets**: `.env` locally, Docker/Swarm/Kubernetes secrets in production. Never commit `.env`.
- **Operational note**: Ollama on CPU is slow. Moderation is async by design, so slowness delays *visibility*, not requests. Use a GPU for real traffic.

---

## 12. Repository layout and files

### 12.1 What each file does (TL;DR)

**Files in the repository today**

| File | What it does |
|---|---|
| `README.md` | This document: the spec for the whole platform (stack, data model, rules, roadmap). |
| `TODO.md` | The task checklist for building the project, with the target file layout. |
| `LICENSE` | MIT license. |
| `docker-compose.yml` | Starts the whole stack: `db` (Postgres), `redis`, `rabbitmq`, `ollama`, `app` (the web server, 2 replicas), `worker` and `nginx` (the only published port, 80). Wires them together with health checks, shared volumes (`pgdata`, `redisdata`, `rabbitmqdata`, `ollamadata`, `media`) and the environment variables the Rust binaries read. |
| `env.example` | Template for `.env` (copy it): database and RabbitMQ credentials, `SESSION_SECRET`, which Ollama models to pull, and the log level. |
| `Dockerfile.app` | Builds the Rust workspace once (with dependency caching) and produces two images from it: **`web`** (HTTP / WebSocket server, health-checked on `/healthz`) and **`worker`** (RabbitMQ consumer, includes `ffmpeg`). |
| `Dockerfile.postgres` | PostgreSQL 17 with `pgvector` (`citext` and `pg_trgm` come with it); loads `schema.sql` on first start and sets a few performance flags. |
| `Dockerfile.nginx` | nginx image that bakes in `nginx.conf` and has a health check. |
| `Dockerfile.ollama` | Ollama image whose entrypoint pulls the models listed in `PULL_MODELS` and only reports healthy once they are ready. |
| `ollama-entrypoint.sh` | The script behind that: starts `ollama serve`, waits for the API, pulls each model, then marks the container ready. |
| `nginx.conf` | Load balancer and front door: spreads traffic over the `app` replicas, rate limits (pages, media, login), proxies WebSockets, caches `/static/`, and serves protected media files after the app authorizes them (`X-Accel-Redirect`). |
| `schema.sql` | The first version of the PostgreSQL schema. It will be regenerated from this spec once the spec is final. |

The layout below is the target. Moving to it is part of the foundations work in [`TODO.md`](TODO.md); until then the files are where the table above says.

### 12.2 Layout

Each service has its own directory with a `Dockerfile`. Rust crates also have a `Cargo.toml`.

```
.
├── README.md
├── TODO.md
├── LICENSE
├── Cargo.toml              # workspace: core, web, worker
├── docker-compose.yml
├── .env.example            # renamed from env.example
├── core/                   # shared library
│   ├── Cargo.toml
│   ├── migrations/         # schema.sql becomes 0001_init.sql
│   └── src/                # models, db, viewer, config, jobs
├── web/                    # axum server
│   ├── Cargo.toml
│   ├── Dockerfile
│   ├── src/
│   ├── templates/          # Askama templates
│   └── static/             # css, js, built-in stickers
├── worker/                 # RabbitMQ consumers
│   ├── Cargo.toml
│   ├── Dockerfile
│   └── src/
├── nginx/                  # Dockerfile, nginx.conf
├── postgres/               # Dockerfile
├── redis/                  # Dockerfile
├── rabbitmq/               # Dockerfile
└── ollama/                 # Dockerfile, entrypoint.sh
```

`web` and `worker` are built with the repository root as the Docker build context, so both can use `core`.

---

## 13. Running and configuring it

### 13.1 Running it

```bash
cp env.example .env         # set real secrets
docker compose up --build   # nginx on http://localhost
docker compose up -d --scale app=4 && docker compose restart nginx   # more replicas
```

The `app`/`worker` images won't build until the Cargo workspace (`core`, `web` and `worker`) and `web/static/` exist, and `docker-compose.yml` points at the new Dockerfiles. Postgres, Redis, RabbitMQ, Ollama and nginx can be brought up on their own: `docker compose up db redis rabbitmq ollama`.

### 13.2 Global limits (`.env`)

All limits are global settings read from `.env` at startup (change the value and restart `app` and `worker`).

| Variable | Default | Meaning |
|---|---|---|
| `MAX_VIDEO_SIZE_MB` | `50` | Largest accepted video upload |
| `MAX_VIDEO_DURATION_SECS` | `600` | Longest accepted video (10 minutes) |
| `MAX_IMAGE_SIZE_MB` | `50` | Largest accepted image upload |
| `MAX_MEDIA_PER_POST` | `10` | Most images and videos on one post |

Size is enforced twice: by nginx (`client_max_body_size`, which must be at least the larger of the two size limits) and by the app, which gives the user a proper error message. Duration is checked in the app with `ffprobe` before the upload is accepted. Two consequences for the infrastructure: the `web` image needs `ffmpeg`/`ffprobe` added (today only the worker has it), and `nginx.conf` should be rendered from a template with the same value so the two can't drift apart (the nginx image supports `envsubst` templates).

### 13.3 Feature flags (`.env`)

Heavy or risky parts of the site can be switched off with a flag, mainly for development and load testing. All default to `true` unless noted.

| Flag | What it controls | When off |
|---|---|---|
| `FEATURE_AI_MODERATION` | Ollama sensitive-content detection on media and post text (the heavy worker job) | The worker still makes thumbnails but skips Ollama and marks content `safe` with `moderation_model = 'disabled'`, so uploads show up immediately and those rows can be re-checked later |
| `FEATURE_AI_VIDEO_ANALYSIS` | Keyframe extraction and AI analysis of videos (the heaviest part) | Videos skip analysis (marked `safe` / `disabled`), images are still checked |
| `FEATURE_AI_CAPTIONS` | AI image descriptions (alt text and hidden description element) | No description is stored |
| `FEATURE_EMBEDDINGS` | Caption embeddings and semantic search | Search falls back to keyword only |
| `FEATURE_TRENDING_JOB` | The periodic job that computes Trending (§4.3) | `/trending` serves the last computed result or is empty |
| `CACHE_ENABLED` | L1 (`moka`) and L2 (Redis) content caches | Every request hits Postgres; useful for debugging stale data |
| `ANON_PAGE_CACHE` | nginx cache for anonymous pages (§6) | Anonymous visitors are served uncached |
| `RATE_LIMIT_ENABLED` | App-level per-user rate limits (§9) | No app-level limits, for load tests |
| `REGISTRATION_OPEN` | Whether `/register` accepts new accounts | Registration page shows "closed" |
| `READ_ONLY_MODE` | Rejects every write (maintenance, migrations) | Site is browse-only |
| `COOKIE_SECURE` | `Secure` attribute on the session cookie | Set `false` for plain-http local development only |
| `MEDIA_DEDUP` | Reuses the stored file when identical content is uploaded again (§7.1) | Every upload is stored and processed separately |
| `DEV_SEED_DATA` (default `false`) | Loads fake users and posts on startup | |

Related tunables that are configuration rather than on/off flags: `OLLAMA_MODERATION_MODEL`, `OLLAMA_CAPTION_MODEL`, `OLLAMA_EMBED_MODEL`, `WORKER_CONCURRENCY`, `STORY_TTL_HOURS` (24), `NOTIFICATION_RETENTION_DAYS`, `MAX_MENTIONS_PER_POST` (10).

**Safety:** any flag that weakens moderation or security (`FEATURE_AI_MODERATION`, `FEATURE_AI_VIDEO_ANALYSIS`, `COOKIE_SECURE`) logs a warning at startup and shows a banner in the admin panel. Optionally the app can refuse to start with them off when `APP_ENV=production`, unless `ALLOW_UNSAFE_FLAGS=true` is also set.

> `env.example` and `docker-compose.yml` do not contain these variables yet.

---

## 14. Roadmap

| Phase | Scope |
|---|---|
| 0 Foundations | Cargo workspace, compose stack up, migrations, `/healthz`, CI, config loading for the `.env` limits and feature flags (§13) |
| 1 Core | Edit history for posts and profiles, username and email changes, register/login, email confirmation (SMTP, `/confirm-email`, unconfirmed accounts behave as anonymous), sessions, profiles, settings, `/welcome/privacy` welcome guide, anonymous browsing of public content, text posts with simple formatting, likes, basic follows |
| 2 Visibility and social graph | `user_privacy` with per-section levels (public / friends / private), per-post visibility (thread starts; replies inherit it), follow approval (with the pending-requests dialog), friends + friends feed, block and mute, the central `Viewer` / `can_view` filter and its test matrix. Done early because every later query depends on it |
| 3 Threads, tags and mentions | `parent_id` replies (visibility inherited from the root), thread view, tags with chip UI, `@mentions` (parsing, `post_mentions`, autocomplete), search by keyword |
| 4 Media | Uploads (limits from `.env`), multiple attachments, hash file names, duplicate detection, admin media removal, pipeline (thumbnail, NSFW, caption, embedding), hide-sensitive, semantic search |
| 5 Extras | Stickers, polls, emoji autocomplete, reposts, stories (with per-story visibility), saved posts and collections, discover feed, trending |
| 6 Notifications and topbar | `notifications` (follow requests, replies, mentions, reposts, likes, poll results, system), per-kind notification settings, bell popup, announcements, topbar |
| 7 Chat | WebSocket, persistence, Redis fan-out, read receipts, typing (with hide-typing setting), chat media, unread badge |
| 8 Moderation | Mod role, view-delete/restore (posts and stories), report post, AI flags on posts and the mod queue, admin panel, hard delete, audit log, account bans (mods and admins), soft IP bans (admins), staff search for banned accounts and deleted posts |
| 9 Account lifecycle | Disable account, permanent deletion with grace period and purge job, data export |
| 10 Hardening | L1/L2 caching incl. anonymous page cache, app-level rate limits, hard IP bans in nginx (generated blocklist + reload watcher), metrics, backups, load testing |
| 11 Scale | MinIO/S3, Postgres read replicas, dedicated search/GPU nodes if needed |
| Maybe | Transcode / compression worker, Kubernetes, everything in §16 |

---

## 15. Open questions and maybes

### Decided

Reposts, stories, saved posts, anonymous browsing, follow approval, friends and the friends feed, block and mute, post reports, AI sensitivity flags, the hide-typing-indicator setting, notifications (separate from chat) and a Trending page are part of the plan (§3 to §10).

- **Visibility** is three levels (`public`, `friends`, `private`) per account section and per post, replacing the old public/private switch. The account setting is the ceiling and a post can only narrow it (§3.2).
- **Replies inherit the root post's visibility** and it cannot be changed per reply (§3.2).
- **Stories have a per-story visibility** (`public | friends | private`) like posts, capped by the account's `stories_visibility` (§3.2).
- **Mentions** (`@username`) are a feature, with a `mention` notification and a `mention_policy` setting (§4.2, §8.2).
- **Bans**: account bans can be issued by mods and admins, IP bans (soft and hard) only by admins and are expected to be rare (§3.7). Normal users and visitors can't find a banned account, and `/u/:username` always shows "This account has been banned". Mods and admins can search banned accounts and their deleted posts.
- **Notifications** now include reposts, likes and poll results, and **every kind has its own on/off setting** except moderation and security messages (§8.2, §8.3).
- **Post text** is plain text with simple inline marks (`*bold*`, `_italic_`, and similar), not Markdown (§4.2).
- **Email** is required and must be confirmed with a long, non-expiring token before an account can do anything. Unconfirmed accounts behave like anonymous visitors (§3.8).
- **Disable account** (hidden, reversible by logging in), **permanent deletion** (grace period, then a purge) and **data export** (§3.8).
- **Edit history** for posts and profiles, visible to the owner and admins; usernames and emails can be changed (§3.9).
- **Media** is named by its SHA-256, optionally deduplicated, never deleted automatically, and a post can hold several images and videos (§7.1).
- **Saved posts** with private collections, and a default collection named `*` (§4.2).
- **Hidden things are not special-cased for followers.** Followers who are not friends see only `public` content.
- **Muted accounts' replies** stay visible in threads. Mute only affects feeds, discover, search and the story tray (§3.5).
- **Avatar** is always visible, even when everything else is private.
- **Turning follow approval off** asks what to do with pending requests: stay pending (default), reject all, accept all (§3.4).
- **Limits** are global and live in `.env`: video 50 MB and 10 minutes, image 50 MB (§13.2).
- **Heavy features** can be switched off with flags in `.env` (§13.3).
- **Rate limits**: lenient for media, tighter for pages (§9).

### Open (the README currently assumes the default in brackets)

1. **Notifications from muted accounts.** (Still created; mute only quiets feeds, discover, search and stories. If you want mute to be quiet everywhere, suppress them.)
2. **Chat badge** counts unread conversations, not unread messages. (Conversations, capped at 99+.)
3. **Does the reply author's own `posts_visibility` apply to their replies?** (Not inside the thread, where only the root's visibility counts. On the author's profile a reply is listed only if the viewer can see the thread and the author's `posts_visibility` also allows them.)
4. **Can mods lift a ban an admin issued?** (No. Mods can only lift bans issued by mods, and cannot ban other mods or admins.)
5. **Can mods see a banned account's `friends` / `private` content?** (No, that stays admin-only. Mods see its public and view-deleted content.)
6. **What does "Skip" on the welcome guide leave?** (Every section stays `private`, with a reminder banner on the profile. The alternative is to apply the Public preset.)
7. **Unconfirmed accounts that never confirm.** (Kept forever. `UNCONFIRMED_ACCOUNT_TTL_DAYS` can delete them so they don't hold usernames.)
8. **What permanent deletion takes with it.** (Everything the account made, including other people's replies under its posts and the DMs it sent. The alternative is to keep other people's replies under a "[deleted]" tombstone.)
9. **Messages from a disabled account.** (They stay visible to the other person, who sees an "Unavailable user".)
10. **The default collection `*`.** (It only holds posts saved without choosing a collection. The `/saved` page has an "All" tab that shows everything saved. Alternative: `*` always lists everything.)
11. **Hard-ban response.** (A static 403 page, so a wrongly banned human can see what happened. The alternative is closing the connection silently with nginx `444`, better against bots.)
12. **Mention defaults.** (`mention_policy` defaults to `everyone`, and at most 10 mentions count per post.)

### Maybe

- **Transcode / compression worker**: a worker that re-encodes video and recompresses images on upload. It would also make the size limits easier to live with.
- **Hosting**: single VPS with Docker Compose now, Kubernetes later?
- **Everything in §16** is kept as a maybe.

---

## 16. Maybes (ideas kept for later)

Kept for later. None of this is in the data model above.

**Email and accounts**

- **Password reset by email**, reusing the mail and token machinery from §3.8. Unlike the confirmation link, reset tokens should expire quickly.
- **Notification emails** and a daily digest, **two-factor login** (TOTP), and a "your sessions" page where users can see and revoke logins.
- **Blocking disposable-email domains** at registration.

**Safety and moderation**

- **Anti-bot signup.** A CAPTCHA (e.g. Cloudflare Turnstile or hCaptcha) on `/register`, and stricter limits for brand-new accounts (posting rate, links, mentions, DMs to non-friends) that relax as the account ages.
- **Appeals and strikes.** A form for appealing a removal or ban that creates a ticket for admins, mod notes on a user, and a strike system (warning, temporary ban, ban) built on the ban kinds.
- **Reports beyond posts.** Report users, stories, comments and chat messages, not only posts.
- **Safety tools:** muted words and tags, a "restrict" option softer than block, a message-requests inbox for DMs from non-friends, author-set "sensitive / spoiler" marks in addition to the AI flag, and author-written alt text that overrides the AI description.

**Legal and housekeeping**

- **Terms and policies.** Terms of Service, Privacy Policy, cookie notice and a minimum-age checkbox at registration. Store `terms_version` / `terms_accepted_at` per user so a "terms updated" notice (§8.2) can require re-acceptance. A copyright takedown process.
- **Cleanup and quotas.** An orphan job that deletes unreferenced media files, and a per-user storage cap.

**Social features**

- Pinning a post on your profile, following a tag, quote reposts, drafts and scheduled posts, a "close friends" list as a fourth visibility level for posts and stories, a verified badge, a profile banner.

**Sharing and SEO**

- Open Graph / Twitter card meta so shared links to public posts and profiles preview nicely, `robots.txt`, a sitemap, `noindex` for anything that is not public, and RSS for public profiles. Anonymous browsing makes these worthwhile.

**Operations**

- An admin dashboard with abuse and queue statistics, regularly tested backup restores, alerts (queue depth, Ollama latency, 5xx rate), partitioning for `messages` and `notifications` when they grow, UI translations (there is a `language` setting but no translation plan), and an accessibility pass (keyboard use, contrast).
