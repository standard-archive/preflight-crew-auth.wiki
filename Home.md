# PreFlight Crew

A secure, Firebase-backed accountability platform for WeThinkCode students, built for the Mobile Development elective (Track 2: Firebase Authentication).

## Overview

Peer accountability only works if you trust who you're working with. PreFlight Crew restricts access to verified `@student.wethinkcode.co.za` accounts, then lets small groups form password-protected "crews" to track daily check-ins and share a task list.

## Tech Stack

- Flutter (web target, Chrome)
- Dart
- Firebase Authentication (`firebase_auth`)
- Cloud Firestore (`cloud_firestore`) — real-time crew data, check-ins, and tasks
- Firestore Security Rules — server-side enforcement of membership and field-level write permissions
- `crypto` package — SHA-256 password hashing for crew access
- `google_fonts` — Inter typeface
- `flutter_animate` — entrance animations

## Core Features

### Authentication
- Signup restricted to `@student.wethinkcode.co.za` addresses
- Mandatory email verification before accessing the app
- Password reset via emailed link
- Auth-state-driven routing (login → verify-email → home)

### Crew System
- Create or join password-protected crews
- Passwords hashed client-side (SHA-256) and verified entirely inside Firestore security rules via `get()` — the hash is never exposed to any client, even the directory listing
- Live directory of existing crews with member counts
- Daily check-in tracking per member, visible crew-wide in real time
- Shared task list — add, complete, see who completed what
- Firestore rules restrict exactly which fields each write can touch

## Screenshots

![Login](https://raw.githubusercontent.com/standard-archive/preflight-crew-auth/main/screenshots/login.png)
![Signup rejected](https://raw.githubusercontent.com/standard-archive/preflight-crew-auth/main/screenshots/signup-rejected.png)
![Verify email](https://raw.githubusercontent.com/standard-archive/preflight-crew-auth/main/screenshots/verify-email.png)
![Crew directory](https://raw.githubusercontent.com/standard-archive/preflight-crew-auth/main/screenshots/crew-directory.png)
![Crew details](https://raw.githubusercontent.com/standard-archive/preflight-crew-auth/main/screenshots/crew-details.png)

See the [Development Log](Development-Log) for a day-by-day build history.
