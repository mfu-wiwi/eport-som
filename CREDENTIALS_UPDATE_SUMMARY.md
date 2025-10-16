# Credentials Update Summary

## Date: October 16, 2025

This document summarizes the credential updates made to the project.

## Files Updated

### 1. `.env` (Frontend Configuration)
**Location:** `senior_project-main/.env`

**Changes:**
- ✅ Updated `NUXT_PUBLIC_BACKEND_API_URL` to production URL
- ✅ Firebase credentials already match (no changes needed):
  - API Key: `AIzaSyAm7B_bdMezQ-rqFjScE593hGGCVBa7VZ0`
  - Auth Domain: `curriculum-statistics.firebaseapp.com`
  - Project ID: `curriculum-statistics`
  - Storage Bucket: `curriculum-statistics.firebasestorage.app`
  - Messaging Sender ID: `51782680110`
  - App ID: `1:51782680110:web:6bc2a46eb9f791892a29bf`

**Current Configuration:**
```env
NUXT_PUBLIC_BACKEND_API_URL=https://senior-project-backend-51782680110.asia-southeast1.run.app
```

### 2. `server/.env` (Backend Database Configuration)
**Location:** `senior_project-main/server/.env`

**Status:** ✅ Created new file

**Configuration:**
```env
DB_USER=root
DB_PASSWORD=
DB_NAME=senior_project
DB_HOST=/cloudsql/curriculum-statistics:asia-southeast1:senior-project-db
```

**Note:** The DB_HOST is configured for Cloud SQL Unix socket connection. For local development, you can comment it out and uncomment the localhost configuration.

### 3. `deploy-frontend-fixed.sh` (Deployment Script)
**Location:** `senior_project-main/deploy-frontend-fixed.sh`

**Status:** ✅ Already configured correctly with the same credentials

**Note:** This file already contains the correct Firebase and backend URL configuration in the `--set-env-vars` parameter.

## Configuration Files That Use These Credentials

### Frontend:
- `nuxt.config.ts` - Reads from environment variables
- `plugins/firebase.ts` - Initializes Firebase with config from nuxt.config

### Backend:
- `server/config/db.js` - Database connection configuration
- `server/server.js` - Main server file

## Database Connection Details

The backend server (`server/config/db.js`) supports two connection modes:

1. **Cloud SQL (Production):**
   - Uses Unix socket: `/cloudsql/curriculum-statistics:asia-southeast1:senior-project-db`
   - Automatically detected if `DB_HOST` starts with `/cloudsql/`

2. **Local Development:**
   - Host: `localhost`
   - Port: `3306`
   - Used when `DB_HOST` is not set or doesn't start with `/cloudsql/`

## Backend API URL

**Production URL:** `https://senior-project-backend-51782680110.asia-southeast1.run.app`

This URL is used for:
- Frontend API calls (via `NUXT_PUBLIC_BACKEND_API_URL`)
- Backend deployment endpoint

## Verification Steps

To verify the configuration is working:

1. **Frontend:**
   ```powershell
   npm run dev
   ```
   Check that the app connects to the production backend.

2. **Backend:**
   ```powershell
   cd server
   npm start
   ```
   Verify database connection is successful.

3. **Deploy Frontend:**
   ```bash
   ./deploy-frontend-fixed.sh
   ```

4. **Deploy Backend:**
   Deploy using Google Cloud Run with the environment variables from `server/.env`

## Security Notes

⚠️ **Important:**
- `.env` files should be added to `.gitignore` to prevent committing sensitive credentials
- The `DB_PASSWORD` is currently empty - update with actual password in production
- Never commit API keys or passwords to version control

## Additional Configuration Files

The following files also reference these configurations but don't require updates:
- `app.yaml` - May contain deployment config
- `cloudbuild.yaml` - CI/CD configuration
- `firestore.rules` - Firebase security rules
