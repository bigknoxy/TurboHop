# Changelog


## [v0.12.14] - 2026-12-13

- chore(deps): bump actions/upload-pages-artifact from 3 to 5 (#36) (65ced18)


## [v0.12.13] - 2026-12-09

- chore(deps): bump google-github-actions/auth from 2 to 3 (#26) (dceb656)


## [v0.12.12] - 2026-12-09

- chore(deps): bump actions/configure-pages from 4 to 6 (#27) (1430f4a)


## [v0.12.11] - 2026-12-08

- chore(deps): bump actions/deploy-pages from 4 to 5 (#29) (42793a9)


## [v0.12.10] - 2026-12-08

- chore(deps): bump actions/checkout from 4 to 7 (#30) (db4ae28)


## [v0.12.9] - 2026-12-08

- ci: add org security workflow (#18) (ba1dee1)
- chore: release v0.12.9 [skip ci] (898d96f)
- chore(deps): bump actions/github-script from 7 to 9 (#31) (c912d26)


## [v0.12.9] - 2026-12-08

- ci: add org security workflow (#18) (ba1dee1)


## [v0.12.8] - 2026-10-27

- chore(deps): bump undici from 7.29.1 to 7.30.1 (#24) (9ced6a2)


## [v0.12.7] - 2026-10-27

- chore(deps-dev): bump vite from 6.4.3 to 6.4.5 (#25) (2d5834a)


## [v0.12.6] - 2026-10-27

- chore(deps): bump @vitest/mocker and vitest (#23) (d1ea7fd)


## [v0.12.5] - 2026-10-18

- chore(deps): bump source-map-js from 1.2.1 to 1.2.2 (#22) (7cbdad5)


## [v0.12.4] - 2026-09-10

- chore(deps-dev): bump vite from 5.4.21 to 6.4.3 (#21) (62fbf7f)


## [v0.12.3] - 2026-09-10

- chore(deps): bump undici from 7.24.7 to 7.29.1 (#20) (706ae87)


## [v0.12.2] - 2026-09-10

- chore(deps): bump @vitest/mocker and vitest (#19) (6d6ea96)


## [v0.12.1] - 2026-05-14




## [v0.12.0] - 2026-05-14

- feat: add session save system for interrupted run recovery (#16) (bf8ee79)


## [v0.11.8] - 2026-05-12

- docs: update Firebase deployment docs and capture lessons learned (1810f23)


## [v0.11.7] - 2026-05-12




## [v0.11.6] - 2026-05-12

- fix(ci): use google-github-actions/auth for Firebase deploy (a9480b3)


## [v0.11.5] - 2026-05-12

- fix(ci): pass GOOGLE_APPLICATION_CREDENTIALS inline instead of env block (a85407b)


## [v0.11.4] - 2026-05-12

- fix(ci): use GOOGLE_APPLICATION_CREDENTIALS for Firebase deploy (4e1ebc9)


## [v0.11.3] - 2026-05-06

- fix(firebase): add site name to firebase.json (92e47e1)


## [v0.11.2] - 2026-05-06

- fix(ci): use FIREBASE_TOKEN instead of GOOGLE_APPLICATION_CREDENTIALS (70ebe39)


## [v0.11.1] - 2026-05-06

- fix(e2e): increase timeout and use waitUntil: load for staging tests (b47629f)


## [v0.11.0] - 2026-05-06

- feat: expand daily rewards to 30-day cycle with milestones and add personal best rank to leaderboard (fcd32fb)


## [v0.10.0] - 2026-05-05

- feat: Gameplay Variety Pass — new enemies, moving platforms, multi-hit armored enemy (#15) (e42d155)


## [v0.9.0] - 2026-05-04

- feat: Visual & Audio Polish Pass - CRT effects, enhanced particles, UI animations (#14) (3b7af12)


## [v0.8.0] - 2026-04-10

- feat: polish all UI screens + Fullscreen API for immersive mode (#13) (0b419f3)


## [v0.7.6] - 2026-04-10

- fix: PWA fullscreen polish — eliminate letterbox, self-host font, add e2e (#12) (76b15b3)


## [v0.7.5] - 2026-04-09

- fix: make PWA truly fullscreen on modern phones, polish menu UI (#11) (8dbc937)


## [v0.7.4] - 2026-04-09

- fix: use service account auth for Firebase deploy (a4c8058)


## [v0.7.3] - 2026-04-08

- fix: revert to FIREBASE_TOKEN auth (f9ca3f0)


## [v0.7.2] - 2026-04-08

- fix: use service account auth instead of deprecated token (00e7d9e)


## [v0.7.1] - 2026-04-08

- fix: add --project flag to firebase deploy command (4d7e1e6)


## [v0.7.0] - 2026-04-08

- feat: dual deploy workflow (GitHub Pages staging → Firebase prod) (17a8ae6)


## [v0.6.0] - 2026-04-07

- feat: Phase 1 social features - Daily Challenges, Leaderboards, Analytics (#8) (d3beabf)


## [v0.6.0] - 2026-04-07

### Phase 1: Social Competition Platform

**Milestone 1: Foundation**
- feat: add IBackendService interface for backend abstraction
- feat: add AnalyticsSystem with event queuing and batching
- feat: add RemoteConfigSystem for feature flags
- feat: add FirebaseService with health checks and circuit breaker
- feat: add Firestore security rules and indexes
- feat: integrate analytics with game events (game_start, game_end, coin_collect, enemy_stomp)

**Milestone 2: Daily Challenges**
- feat: add DailyChallengeSystem with deterministic seed generation
- feat: add LeaderboardScene for daily and global rankings
- feat: add DailyChallengeBanner UI component to menu
- feat: integrate ScoreSystem with Firebase backend
- feat: add score submission with replay input tracking
- feat: add 25 unit tests (85% coverage)

**Infrastructure**
- feat: Firebase project setup (Firestore, Auth, Remote Config)
- feat: Feature flags for gradual rollout (daily_challenge_enabled, ghost_racing_enabled, leaderboard_enabled)
- feat: Offline-first architecture with localStorage persistence
- feat: Circuit breaker pattern for backend failures

## [v0.5.3] - 2026-04-06

- chore: add test artifacts to gitignore (9208e63)


## [v0.5.2] - 2026-04-05

- fix: eliminate black bars on mobile + add documentation rules (#7) (01d78b6)


## [v0.5.1] - 2026-04-05

- fix: fill entire screen on mobile + add PR workflow rules (#6) (cbf7a86)


## [v0.5.0] - 2026-04-05

- feat: install prompt, HOME button, unit tests & project guide (#5) (8d81663)


## [v0.4.0] - 2026-04-05

- feat: fullscreen mode, PWA support & version display (#4) (0a59f0f)


## [v0.3.0] - 2026-04-05

- feat: v3 professional polish, content & accessibility (#3) (48202ad)


## [v0.2.1] - 2026-04-05

- fix: correct README badge, changelog history, and release workflow (37cd26f)

## [v0.2.0] - 2026-04-05

- feat: add 8 major engagement features for v2 (cfd631e)

## [v0.1.4] - 2026-04-05

- ci: trigger branch protection setup on this push (d9420b2)

## [v0.1.3] - 2026-04-05

- ci: add workflow to setup branch protection rules (dec3553)

## [v0.1.2] - 2026-04-05

- chore: add branch protection setup script (d713a2f)

## [v0.1.1] - 2026-04-05

- fix: correct GitHub Pages base path to match repo casing (8546959)

## [v0.1.0] - 2026-04-05

- feat: TurboHop SNES-style endless platformer game (#1) (3440dff)
