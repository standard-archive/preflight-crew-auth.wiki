# Development Log

## Day 14 — Profile screen and crew-join placeholder
Built the initial home/profile screen with a logout button and a placeholder crew-join UI (fake delay, no real backend).

## Day 15 — UI polish and testing
Added Google Fonts (Inter) theming app-wide, and `flutter_animate` fade/scale entrance animations on login and signup screens. Fixed the widget test's missing Material import and added `pumpAndSettle()` to handle animation timers.

## Day 16 — Real Firestore-backed crew join
Replaced the placeholder join logic with a real Firestore transaction: creates a crew document if it doesn't exist, or adds the user to an existing one, with a live member list.

## Day 17 — Crew directory with subcollections
Redesigned the data model to separate public crew info (name, member count) from a `members` subcollection, enabling a browsable directory that shows crews a user hasn't joined yet without exposing member details to non-members.

## Day 18 — Password-protected crews
Added SHA-256 password hashing on crew creation and join. The hash is stored in an unreadable `private/config` subdocument and verified entirely inside Firestore security rules via `get()`, so the password is never exposed to any client — including the public directory listing.

## Day 19 — Daily check-ins and shared tasks
Added a `lastCheckInDate` field per member for daily accountability tracking, and a shared `tasks` subcollection per crew — any member can add or complete a task, visible to the whole crew in real time.

## Day 20 — Visual redesign
Redesigned login and signup screens with a gradient background, glass-morphism cards, and hover animations for a cohesive, polished look.

## Day 21 — Test fixes and wrap-up
Fixed the widget test broken by the Day 20 label text changes. Captured final screenshots and wrote project documentation.
