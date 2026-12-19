# Books Tab: Edit Tab + Auto-fill Metadata

**Date:** 2026-12-19
**Type:** Feature
**Components:** Books Tab (Frontend + Backend)

## Summary
Refactored the Books tab profile view: moved edit fields to a dedicated "Edit" tab, added auto-fill functionality to fetch author and description from Anna's Archive.

## Changes

### Frontend (web/)

**index.html:**
- Added new "Edit" tab button in the tab list (next to "More like this")
- Created new `books-panel-edit` tab panel with the edit form
- Moved edit form (`books-edit` div) from Info panel to Edit panel
- Added "Auto-fill" button with refresh icon next to "Save details"
- Edit tab only shows for library books (hidden for search results)

**app.js:**
- Updated `booksProfileTab()` to handle new 'edit' tab and call `booksLoadEditForm()` when activated
- Updated `booksOpenProfile()` to show/hide Edit tab for library books
- Removed inline edit form loading from `booksOpenProfile()` (now in `booksLoadEditForm()`)
- Added `booksLoadEditForm()` - loads current book data into edit form when Edit tab is opened
- Added `booksAutoFillMeta()` - calls `/api/books/enrich` to fetch missing author/description from Anna's Archive
  - Only fills empty fields (preserves user-entered data)
  - Shows spinner while fetching
  - Reports success/failure via status toast
- Added event listener for `books-edit-autofill` button

**style.css:** (no changes needed - existing tab/panel styles work)

### Backend (eden/)

**api.py:**
- Added `BookEnrichBody` model (title + author)
- Added `POST /api/books/enrich` endpoint:
  - Requires household membership
  - Calls `enrich_book_meta()` from books.py
  - Returns enriched metadata (author, description, cover_url, md5, source_url)
  - Handles errors gracefully (400 for search errors, 500 for unexpected)

**books.py:** (existing - used by new endpoint)
- `enrich_book_meta()` searches Anna's Archive by title+author
- Scores results by title/author match quality
- Fetches full details (including description) via `catalog.details()` for best match
- Returns dict with available metadata fields

## User Flow

1. User opens a book from their library → Profile view opens on "Info" tab
2. User clicks "Edit" tab → Edit form loads with current title/author/description
3. User clicks "Auto-fill" button → Eden searches Anna's Archive for the book
4. If found, missing author/description fields are populated automatically
5. User can manually edit any field, then click "Save details"
6. Cover upload still works via "Upload cover" button

## Key Features
- **Manual fallback preserved**: User-entered data never overwritten by auto-fill
- **Only fills empty fields**: Auto-fill only populates blank author/description
- **Tab separation**: Clean Info tab (read-only), Edit tab (write), Links tab, More Like This tab
- **Library only**: Edit tab only appears for books in user's library (not search results)

## Testing
- Verified Python syntax compiles correctly
- Verified JavaScript syntax compiles correctly
- Smoke test passed (health check + panel served)
- Installer built successfully: `Eden Setup 1.0.8.exe`