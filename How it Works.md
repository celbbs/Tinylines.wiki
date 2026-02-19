_Owner: Team | Last updated: 2026-02-18 | Status: Current_

# How it Works

## Purpose
This document provides a brief overview of the TinyLines software design.

---

## Overview

TinyLines is a **local-first journaling app**. All data is stored directly on the user's device as files. There is no server, no login, and no network call in the current build. Optional cloud backup via Firebase is planned but not yet implemented.

The app is built with **Flutter** (Dart) and follows an MVVM-like layered architecture:

```
Screens (UI)
    ↕  read/write via Provider
JournalProvider (state manager — ChangeNotifier)
    ↕  async calls
StorageService (file I/O)
    ↕
Local Files (.md + .json per entry)
```

State changes propagate upward through `notifyListeners()`, which triggers UI rebuilds in any `Consumer<JournalProvider>` widget.

---

## Key Algorithms / Flows

### 1. App Startup — Loading All Entries

```
App launches
  → main.dart creates ChangeNotifierProvider<JournalProvider>
  → JournalProvider constructor calls loadEntries()
  → StorageService.loadAllEntries()
      → lists all .json files in journal_entries/ directory
      → for each .json: reads metadata + matching .md for content
      → assembles JournalEntry list
      → sorts newest-first by date
  → JournalProvider._entries populated
  → notifyListeners()
  → HomeScreen rebuilds: calendar dots + recent entries list
```

### 2. Creating a New Entry (FAB tap)

```
User taps FAB (+) on HomeScreen
  → _createNewEntry(context) called
  → JournalProvider.hasEntryForDate(today)?
      YES → _viewEntry(todayEntry) → navigate to EntryEditorScreen(entry: todayEntry)
      NO  → navigate to EntryEditorScreen()   [no date or entry passed = today, new]
  → User types content, optionally adds a photo
  → User taps Save
  → EntryEditorScreen calls JournalProvider.createEntry(content, imageFile?)
      → JournalEntry.create(content: content) [factory: uses today's date as ID]
      → JournalProvider.saveEntry(entry, imageFile?)
          → if imageFile: StorageService.saveImage() → copies to journal_entries/{id}.{ext}
          → StorageService.saveEntry() → writes {id}.md + {id}.json
          → adds entry to _entries list, re-sorts
          → notifyListeners()
  → HomeScreen calendar shows green dot for today
```

### 3. Editing an Existing Entry

```
User taps a date on the calendar (or an entry card in recent list)
  → HomeScreen._onDaySelected(date)
  → JournalProvider.getEntryForDate(date) → returns JournalEntry
  → navigate to EntryEditorScreen(entry: existingEntry)
  → User edits content / replaces image
  → User taps Save
  → EntryEditorScreen calls JournalProvider.updateEntry(id, newContent, newImageFile?, removeImage?)
      → if removeImage: StorageService.deleteImage(existingPath)
      → entry.copyWith(content: newContent, clearImagePath: removeImage)
      → JournalProvider.saveEntry(updatedEntry, imageFile?)
          → saves to disk, updates _entries[index]
          → notifyListeners()
```

### 4. Deleting an Entry

```
User taps Delete in EntryEditorScreen
  → confirmation dialog shown
  → User confirms
  → JournalProvider.deleteEntry(id)
      → StorageService.deleteEntry(id)
          → deletes {id}.md
          → deletes {id}.json
          → (image already cleaned up by updateEntry if image was removed before delete)
      → _entries.removeWhere((e) => e.id == id)
      → notifyListeners()
  → Navigator.pop() → back to HomeScreen
  → Calendar dot for that date disappears
```

### 5. Image Attachment Flow

```
User taps image area or edit button in EntryEditorScreen
  → ImagePicker.pickImage(source: gallery, maxWidth: 1920, maxHeight: 1920, quality: 85)
  → _selectedImage = File(picked.path)   [held in widget state, not yet saved]
  → Image preview shown in editor
  → On Save: JournalProvider.saveEntry(entry, imageFile: _selectedImage)
      → StorageService.saveImage(imageFile, entryId)
          → copies file to journal_entries/{entryId}.{ext}
          → returns new absolute path
      → entry.copyWith(imagePath: newPath)
      → saves updated entry to disk
```

### 6. Calendar Event Markers

The `TableCalendar` widget calls its `eventLoader` callback for every visible day:

```dart
eventLoader: (day) {
  return provider.hasEntryForDate(day) ? [true] : [];
}
```

`hasEntryForDate` is an O(n) linear scan of the in-memory `_entries` list. Since typical journals have hundreds (not millions) of entries, this is fast enough. The result is a green dot shown below any day that has an entry.

---

## Why This Design

### One entry per day
Enforcing a single entry per date keeps the data model simple and directly supports the "tiny line" concept. The date-based `id` (`YYYY-MM-DD`) is both the file name and the primary key, making lookups trivial.

### Dual-file storage (`.md` + `.json`)
- The `.md` file makes entry content **human-readable** directly on the filesystem
- The `.json` file stores **structured metadata** (timestamps, image path) that is machine-readable
- This separation makes future migration to cloud storage easier: content and metadata can be synced independently

### Provider pattern (not BLoC or Riverpod)
Provider with `ChangeNotifier` was chosen for its simplicity and the team's familiarity with it. It provides reactive UI updates without the boilerplate of BLoC or the newer paradigm shift of Riverpod. For an app of this scope, it is the right level of complexity.

### Local-first
No network dependency means the app works offline by default. Firebase sync is planned as an additive layer — entries always save locally first.

---

## Further Reading

- [System Design (with diagrams)](<System Design-(with-diagrams)>) — component diagram and data flow overview
- [Decision Log (short design notes)](<Decision-Log-(short-design-notes)>) — audit trail of key design decisions
- [Data Model & Schemas](<Data-Model-&-Schemas>) — entity field definitions and storage format details

