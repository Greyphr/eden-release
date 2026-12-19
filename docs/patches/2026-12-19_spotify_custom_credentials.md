# Spotify Custom Credentials Feature

**Date:** 2026-12-19
**Type:** Feature
**Components:** Settings (Integrations), Backend API, Spotify Service

## Summary
Added support for per-user Spotify developer credentials (Client ID, Client Secret) in the Integrations settings pane. Users can now configure their own Spotify app credentials instead of relying solely on the global `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` environment variables.

## Changes

### Frontend (web/)
- **index.html**: Added Spotify credentials configuration section in Integrations pane with:
  - Client ID input field (password type)
  - Client Secret input field (password type)
  - Test Connection button (validates credentials via client credentials flow)
  - Save button (stores encrypted credentials)
  - Clear button (removes custom credentials)
  - Status display (shows if custom credentials are configured)

- **app.js**: Added Spotify config handlers:
  - `loadSpotifyConfig()` - fetches current config status
  - `testSpotifyConfig()` - tests credentials via `/api/account/test-connection`
  - `saveSpotifyConfig()` - saves credentials via `/api/account/api-key`
  - `clearSpotifyConfig()` - removes credentials
  - Auto-loads config when Integrations pane opens

### Backend (eden/)
- **config.py**: Added `spotify_client_secret` field to Settings class with environment variable `SPOTIFY_CLIENT_SECRET` support (reads from secrets file)

- **users.py**: 
  - Modified `set_api_key()` to accept optional `secret` parameter
  - Spotify credentials stored as encrypted JSON: `{"client_id": "...", "client_secret": "..."}`
  - Added `get_spotify_credentials(user_id)` - returns decrypted credentials dict
  - Added `has_spotify_credentials(user_id)` - checks if user has custom credentials

- **api.py**:
  - Updated `APIKeyBody` and `TestConnectionBody` models to include optional `secret` field
  - Modified `/api/account/api-key` to pass `secret` to `users.set_api_key()`
  - Updated `/api/account/test-connection` for Spotify to use client credentials flow with provided credentials
  - Added `/api/account/spotify-config` endpoint to check if user has custom credentials configured

- **tools/spotify.py**:
  - Added `_get_user_credentials(user_id)` - retrieves user's custom credentials
  - Added `_get_client_credentials(user_id)` - returns user's credentials or falls back to global settings
  - Added `is_configured_for_user(user_id)` - checks if Spotify is configured for specific user
  - Modified `begin_login()` to use user's custom client_id and store credentials in pending state
  - Modified `finish_login()` to use stored client_id/client_secret from pending state
  - Modified `_access_token()` to use user's custom credentials when refreshing tokens

- **diagnose.py**: Updated diagnostic settings to include `spotify_client_secret`

### Configuration
- **.env.example**: Added `SPOTIFY_CLIENT_SECRET=` environment variable
- **scripts/init_secrets.sh**: Added prompt for `spotify_client_secret` during secrets initialization

## Usage
1. User creates a Spotify app at developer.spotify.com
2. Adds redirect URIs for each address they access Eden at (e.g., `http://127.0.0.1:8080/api/spotify/callback`)
3. Opens Eden Settings → Integrations
4. Enters Client ID and Client Secret
5. Clicks "Test Connection" to verify credentials work
6. Clicks "Save" to store encrypted credentials
7. Connects Spotify in the Spotify tab - now uses their custom app

## Security
- Credentials encrypted using Fernet (same vault as other secrets)
- Stored per-user in database `vault` table with name='spotify'
- Client Secret never exposed in API responses (only shows `configured: true/false`)
- Falls back to global credentials if user hasn't configured custom ones

## Testing
- Verified Python syntax compiles correctly
- Verified JavaScript syntax compiles correctly
- Backend endpoints return appropriate responses for configured/unconfigured states