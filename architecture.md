MindLog – Architecture Overview

1. Project core idea
- **Concept**: Interstitial journaling for developers – quick notes, micro-tasks, and context captured in a chat-like interface.
- **Metaphor**: “Chatting with your brain.”
- **Positioning**: Operational log that blends task tracking (what I’m doing) with lightweight emotional context (how I feel). It is not a full project manager.

2. Tech stack
- **Framework**: Flutter (Dart).
- **Backend**: Supabase (PostgreSQL + GoTrue Auth).
- **State management**: `flutter_riverpod` (v2).
- **UI**: Dark mode only, developer‑centric look (e.g. JetBrains Mono, muted palette).
- **Key libraries**: `supabase_flutter`, `google_fonts`, `intl`, `timeago`, `flutter_animate`, `uuid`.

3. High‑level structure
```text
lib/
├── core/
│   ├── constants/    # Env vars, keys
│   ├── theme/        # AppTheme, color palettes
│   └── utils/        # Date formatters, parsers, helpers
├── features/
│   ├── auth/         # Login page, auth repository/controller
│   └── journal/      # Journal feed, input bar, journal repository
└── main.dart         # App entrypoint and root configuration
```

4. Data model (Supabase)
- **profiles**
  - `id` (uuid, PK)
  - `username` (text)
  - `preferences` (jsonb)

- **entries**
  - `id` (uuid, PK)
  - `user_id` (uuid, FK → profiles.id)
  - `content` (text) – raw markdown/body
  - `entry_type` (text) – e.g. `task`, `note`, `reflection`
  - `status` (text) – e.g. `todo`, `done`, `blocked`, `dropped`
  - `metadata` (jsonb) – tags (like `#work`) and mood
  - `created_at` (timestamptz) – primary sort key

5. Core interaction patterns
- **Now bar**: Fixed bottom input bar (chat-style) for fast capture.
- **Smart parsing**: Client-side parsing for checkboxes (`[]`) and tags (`#tag`).
- **Task anchoring**: Most recent “todo” entry can stay visually emphasized until completed.
- **Optimistic UI**: Entries appear immediately; Supabase sync runs in the background.

6. Current implementation status
- Flutter project created and wired to Supabase.
- Dependencies (Supabase, Riverpod, etc.) added to `pubspec.yaml`.
- Supabase client initialized in `main.dart`.
- Authentication flow in progress (`AuthGate` + `LoginPage`), with a basic journal screen wired to the `entries` table.