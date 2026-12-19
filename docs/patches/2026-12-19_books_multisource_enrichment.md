# Books Tab: Multi-Source Internet Enrichment (Google Books + Open Library + Anna's Archive)

**Date:** 2026-12-19
**Type:** Feature Enhancement
**Components:** Books Tab (Backend)

## Summary
Enhanced the "Auto-fill" feature to search multiple online book databases, not just Anna's Archive. Now pulls from:
1. **Anna's Archive** (primary - for title/author/cover/md5/source)
2. **Google Books API** (free, no key required - for description, cover, ISBN, page count, publisher, categories)
3. **Open Library API** (free, no key required - for cover, ISBN, page count, publisher, publish date, subjects)

## Changes

### Backend (eden/books.py)

**Updated `enrich_book_meta()`** - now searches all three sources and merges results:
- Anna's Archive remains primary for title/author/cover/MD5
- Google Books fills: `description`, `cover_url` (high-res), `isbn`, `page_count`, `publisher`, `published_date`, `categories`
- Open Library fills: `cover_url`, `isbn`, `page_count`, `publisher`, `published_date`, `categories` (subjects)
- **Merge strategy**: Only fills empty fields (never overwrites existing data)
- Graceful fallback: if one source fails, others still work

**Added `_enrich_google_books(title, author)`**:
- Calls `https://www.googleapis.com/books/v1/volumes?q=...`
- No API key required for basic usage
- Parses volumeInfo for metadata
- Forces HTTPS for cover images

**Added `_enrich_open_library(title, author)`**:
- Calls `https://openlibrary.org/search.json?q=...`
- No API key required
- Generates cover URL from `cover_i`: `https://covers.openlibrary.org/b/id/{id}-L.jpg`
- Extracts ISBN, page count, publisher, first publish year, subjects

### Frontend (web/app.js)
- No changes needed - existing `booksAutoFillMeta()` calls `/api/books/enrich` which now returns enriched data from all sources

### API (eden/api.py)
- No changes needed - existing `/api/books/enrich` endpoint uses updated `enrich_book_meta()`

## User Experience
1. User opens library book → clicks **Edit** tab
2. Clicks **Auto-fill** button
3. Eden searches **all three sources in parallel**:
   - Anna's Archive (for MD5, source URL, download links)
   - Google Books (for description, high-res cover, ISBN, publisher info)
   - Open Library (for cover, ISBN, subjects, publish date)
4. Missing fields populated automatically (author, description, cover, ISBN, etc.)
5. User can manually edit any field, then Save

## Benefits
- **Works offline/blocked**: If Anna's Archive is blocked (DDoS-Guard), Google Books/Open Library still work
- **Richer metadata**: Gets description, ISBN, page count, publisher, categories from multiple sources
- **Better covers**: Google Books provides extraLarge/large/medium thumbnails; Open Library provides L size
- **No API keys needed**: All three sources free for basic usage
- **Privacy**: Direct HTTPS requests, no tracking

## Testing
- Verified Python syntax compiles
- Smoke test passed (health check + panel served)
- Installer built: `Eden Setup 1.0.8.exe`