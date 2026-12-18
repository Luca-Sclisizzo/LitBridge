# 2. Zotero

Zotero syncs **two different things**:

- **Data** (metadata, collections, tags, notes): through your zotero.org account.
- **Files** (PDFs and other attachments): through WebDAV on Nutstore, so you don't use up Zotero's free storage quota.

## Set up file syncing with WebDAV

1. Open Zotero → **Settings** (macOS: `Zotero → Settings`, or `⌘ ,`) → **Sync**.
2. Under **Data Syncing**, sign in with your zotero.org account.
3. Under **File Syncing**, choose **WebDAV** instead of "Zotero".
4. Fill in:
   - **URL**: `https://dav.jianguoyun.com/dav/zotero/` (the `zotero` folder must already exist on Nutstore; create it from the website if needed)
   - **Username**: your Nutstore email
   - **Password**: the app password (see [01-nutstore.md](01-nutstore.md))
5. Click **Verify Server**. If Zotero offers to create its service files, accept.

## Useful checks

- Enable *Sync full-text content* only if you want full-text search on your other devices too.
- Repeat the configuration on every device: the WebDAV password does not follow your account.

## Local data folder

Keep Zotero's data folder (the `zotero.sqlite` database) **outside** any folder synced by another service: the database must not be synced as a plain file, Zotero's own sync handles it.

> **To verify:** the path of your data folder (`Settings → Advanced → Files and Folders`).
