_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# System Design (with diagrams)

> The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.

## Big picture
### Components
- Client/UI: Flutter app running on iOS/Android, handles user input, displays journal entries, and local caching.
- API/service(s): Dart backend (or Firebase functions) for syncing journal entries, handling “on this day” queries, and user authentication.
- Data store(s): Firebase Firestore or other NoSQL DB for persistent cloud backup, local TBD.
- External dependencies: Firebase Auth, push notifications, optional analytics

### Data flow
1. User creates a journal entry in the Flutter app.
2. Entry is stored locally.
3. Flutter app sends entry to backend API or directly to Firestore for cloud backup.
4. Backend validates, stores, and timestamps the entry.
5. “On this day” feature queries cloud DB and returns past entries to the app.
6. App displays entries to the user and optionally triggers notifications.

## Diagram
Use a simple diagram that communicates the main parts and how they talk.

```mermaid
flowchart LR
  User --> Flutter App [Flutter UI]
  FlutterApp --> Local Storage
  FlutterApp --> Cloud DB / Backend API
  CloudDB --> FlutterApp
```

## Key assumptions
- The “on this day” feature only needs entries from the same device or synced cloud entries.
- User data is private; authentication via Firebase Auth or similar.

## Notes for diagrams, images, and rich docs
- Design Document: https://docs.google.com/document/d/1pPdiDSetis3yFe8tUgrDAbFqmtobNAEKGOIvgRKbJ8o/edit?usp=sharing

