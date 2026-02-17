# MindLog

# MindLog

MindLog is a minimalist, dark-themed app designed for **Interstitial Journaling**. It helps you capture thoughts, tasks, and breaks in real-time, allowing you to "reset" your brain between activities.

## What is Interstitial Journaling?

Interstitial Journaling is a productivity technique where you write down your thoughts, current status, and next steps during the breaks (interstices) between tasks. Instead of keeping everything in your head, you offload it instantly.

**How it helps:**
-   **Clear your mind**: Reduces cognitive load by dumping mental RAM.
-   **Mindful transitions**: Creates a conscious break between finishing one task and starting another.
-   **Track flow**: Provides a timestamped log of your day, helping you see where your time actually goes.

**Why MindLog?**
MindLog is built specifically for this workflow. It mimics a chat interface, making logging as fast and natural as texting.
-   **Instant Capture**: Open the app and start typing immediately.
-   **Auto-Timestamping**: Every entry is automatically tracked by time.
-   **Zero Friction**: No titles, no complex formatting—just your raw thoughts.

## Features

-   **Google Sign-In**: Secure authentication using Google credentials.
-   **Cloud Sync**: Real-time data synchronization via Supabase.
-   **CRUD Operations**: Create, Read, Update, and Delete journal entries.
-   **Search**: Instant search to find past entries by keyword.
-   **Dark Mode**: A sleek user interface.
-   **Cross-Platform**: Support for iOS and Android.

## Tech Stack

-   **Frontend**: Flutter (Dart)
-   **Backend**: Supabase (PostgreSQL, Auth, Realtime)
-   **State Management**: StatefulWidget & Riverpod
-   **Authentication**: Google OAuth 2.0

## Installation & Setup

### Prerequisites

-   Flutter SDK installed.
-   A Supabase project.

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/mindlog.git
cd mindlog
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Supabase Configuration

This project relies on Supabase for backend services. You need to set up a project and create the necessary tables.

1.  **Create a table** named `entries`:
    ```sql
    create table entries (
      id uuid default gen_random_uuid() primary key,
      created_at timestamp with time zone default timezone('utc'::text, now()) not null,
      user_id uuid references auth.users not null,
      content text not null,
      entry_type text default 'note'::text
    );
    ```

2.  **Enable Row Level Security (RLS)**:
    -   Go to Authentication > Policies.
    -   Enable RLS for `entries`.
    -   Add policies to allow users to `SELECT`, `INSERT`, `UPDATE`, and `DELETE` only their own data.

3.  **Update Credentials**:
    -   Create a `.env` file in the root directory.
    -   Add the following variables:
        ```env
        SUPABASE_URL=your_supabase_url
        SUPABASE_ANON_KEY=your_supabase_anon_key
        GOOGLE_WEB_CLIENT_ID=your_google_web_client_id
        GOOGLE_IOS_CLIENT_ID=your_google_ios_client_id
        ```

### 4. Run the App

```bash
flutter run
```

## Architecture

MindLog follows a feature-based architecture.

```mermaid
graph TD
    User[User] -->|Interacts| UI[Flutter UI]
    UI -->|Auth| Google[Google Sign-In]
    UI -->|Data| Supa[Supabase Client]
    Supa -->|HTTPS/WSS| Cloud[Supabase Cloud]
    Cloud -->|Auth| AuthDB[Auth Users]
    Cloud -->|Data| DB[(PostgreSQL Database)]
```

### Directory Structure

```
lib/
├── features/
│   ├── auth/           # Login & Authentication logic
│   └── journal/        # Journal entry management
├── main.dart           # Entry point & App configuration
```

## How to Contribute

Contributions are welcome.

1.  Fork the project.
2.  Create your Feature Branch.
3.  Commit your changes.
4.  Push to the branch.
5.  Open a Pull Request.

## License

Distributed under the MIT License. See `LICENSE` for more information.
