# TODO

The spec is in [README.md](README.md). `§` points to its sections.

## Target layout

```
.
├── Cargo.toml              # workspace: core, web, worker
├── docker-compose.yml
├── .env.example
├── core/                   # shared library
│   ├── Cargo.toml
│   ├── migrations/
│   └── src/
│       ├── lib.rs
│       ├── config.rs       # .env limits and feature flags
│       ├── error.rs
│       ├── db.rs           # connection pool, migrations
│       ├── viewer.rs       # Viewer, can_view
│       ├── jobs.rs         # RabbitMQ message types
│       └── models/
│           ├── mod.rs
│           ├── user.rs     # user, settings, privacy, session, email token, data export
│           ├── revision.rs     # post and profile revisions
│           ├── social.rs   # follow, block, mute
│           ├── post.rs     # post, like, repost, tag, mention, saved
│           ├── poll.rs
│           ├── media.rs    # media, upload, sticker
│           ├── story.rs
│           ├── chat.rs
│           ├── notification.rs
│           └── moderation.rs  # report, ban, audit log
├── web/
│   ├── Cargo.toml
│   ├── Dockerfile
│   ├── src/                # main.rs, state.rs, routes/, auth/, ws/
│   ├── templates/
│   └── static/
├── worker/
│   ├── Cargo.toml
│   ├── Dockerfile
│   └── src/                # main.rs, consumer.rs, jobs/
├── nginx/                  # Dockerfile, nginx.conf
├── postgres/               # Dockerfile
├── redis/                  # Dockerfile
├── rabbitmq/               # Dockerfile
└── ollama/                 # Dockerfile, entrypoint.sh
```

## 0. Foundations

### Project init
- [ ] Create the Cargo workspace with `core`, `web`, `worker`
- [ ] Create the Rust files from the layout above
- [ ] Write `web/Dockerfile` and `worker/Dockerfile` (build from repo root so they can use `core`; add ffmpeg to both)
- [ ] Move nginx, postgres and ollama files into their own dirs
- [ ] Add Dockerfiles for redis and rabbitmq
- [ ] Update `docker-compose.yml` for the new paths
- [ ] Rename `env.example` to `.env.example`, add all limits and flags (§13)
- [ ] Add `.gitignore` and `.dockerignore`

### Model
- [ ] Update the schema to match the spec (§3, §4), including email tokens, data exports, saved posts and collections
- [ ] Add `media_uploads` and the revision tables, allow multiple ordered attachments per post
- [ ] Turn `schema.sql` into `core/migrations/0001_init.sql`
- [ ] Write the Rust structs and enums in `core/src/models/`

### Base
- [ ] Config loading, with warnings for unsafe flags
- [ ] Database pool and migrations
- [ ] `/healthz`, logging
- [ ] Compose stack starts
- [ ] CI (format, lint, test, build)

## 1. Core
- [ ] Register, login, logout, sessions, CSRF
- [ ] Email confirmation (SMTP worker job, resend, change address, live status)
- [ ] Mail catcher container for development
- [ ] `/welcome/privacy` guide
- [ ] Profiles and settings
- [ ] Anonymous browsing
- [ ] Text posts with simple formatting, edit, delete own (view-delete)
- [ ] Post revisions, visible to owner and admin (§3.9)
- [ ] Profile revisions
- [ ] Change username (reserve old names, redirect)
- [ ] Change email (confirm new address, notify old)
- [ ] Likes
- [ ] Basic follows, Following feed

## 2. Visibility and social graph
- [ ] Central `Viewer` / `can_view` filter
- [ ] Per-section privacy levels
- [ ] Per-post visibility
- [ ] Follow approval and follow requests
- [ ] Friends and Friends feed
- [ ] Block and mute
- [ ] Visibility test matrix

## 3. Threads, tags and mentions
- [ ] Replies and thread view
- [ ] Tags with chip UI, tag page
- [ ] `@mentions` with autocomplete
- [ ] Keyword search

## 4. Media
- [ ] Upload with validation, size and duration limits, EXIF stripping
- [ ] Multiple images and videos per post (`MAX_MEDIA_PER_POST`), kept in revisions
- [ ] File names and URLs from SHA-256
- [ ] Duplicate detection (`MEDIA_DEDUP`)
- [ ] Protected file serving (`X-Accel-Redirect`), access checked through every use of a file
- [ ] Never delete media automatically
- [ ] RabbitMQ publisher and worker consumer
- [ ] Thumbnails and video keyframes
- [ ] NSFW classifier
- [ ] Ollama captions and post text check
- [ ] Hide sensitive media
- [ ] Embeddings and semantic search

## 5. Extras
- [ ] Stickers
- [ ] Polls
- [ ] Emoji autocomplete
- [ ] Reposts
- [ ] Stories (visibility, views, hide on expiry)
- [ ] Saved posts and collections
- [ ] Discover feed
- [ ] Trending job and page

## 6. Notifications and topbar
- [ ] Notifications with grouping, live count and cleanup
- [ ] Notification settings
- [ ] Bell popup and `/notifications`
- [ ] Announcements
- [ ] Topbar (logged in, logged out, small screens)

## 7. Chat
- [ ] WebSocket and Redis pub/sub
- [ ] Direct and group conversations, message history
- [ ] DM policy and block checks
- [ ] Read receipts and typing indicator
- [ ] Media and stickers in chat
- [ ] Unread badge

## 8. Moderation and admin
- [ ] Roles and permissions
- [ ] View-delete and restore, hard delete
- [ ] Reports and mod queue
- [ ] Admin panel
- [ ] Admin media search, recovery and manual removal
- [ ] Audit log
- [ ] Account bans and soft IP bans
- [ ] Staff search for banned and deleted content

## 9. Account lifecycle
- [ ] Disable account
- [ ] Permanent deletion with grace period and purge job
- [ ] Data export, including revisions and their media

## 10. Hardening
- [ ] L1 (`moka`) and L2 (Redis) caching
- [ ] Anonymous page cache in nginx
- [ ] App-level rate limits
- [ ] Hard IP bans in nginx with reload watcher
- [ ] Security headers, CSP, real client IP
- [ ] Metrics
- [ ] Backups
- [ ] Load testing

## 11. Scale
- [ ] MinIO / S3
- [ ] Postgres read replicas
- [ ] Separate search / GPU nodes if needed

## Maybe
- [ ] FYP feed
- [ ] Transcode / compression worker
- [ ] Orphan media cleanup job
- [ ] Kubernetes
- [ ] Other ideas in §16
