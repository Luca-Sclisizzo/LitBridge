# 3. Obsidian + the Nutstore Sync plugin

An Obsidian vault is just a folder of Markdown files. It is synced with the community plugin **Nutstore Sync**, which talks WebDAV to Nutstore (the same server Zotero uses).

## Installing the plugin

1. Obsidian → **Settings → Community plugins**.
2. Turn off *Restricted mode* if it is on.
3. **Browse** → search for **Nutstore Sync** → **Install** → **Enable**.

## Configuration

1. Open the plugin settings.
2. Enter:
   - **Server**: `https://dav.jianguoyun.com/dav/`
   - **Account**: your Nutstore email
   - **Password**: the app password dedicated to Obsidian
3. Choose the **remote folder** that holds the vault, e.g. `obsidian-vault/`.
4. Run a first manual sync and check that the files show up on Nutstore.

## Related guide

For a consistent format for your literature notes, see the [Obsidian Notes Style guide](03b-notes_style.md).

## Good practices

- On a new device: create an **empty** vault, install the plugin, set the credentials and run the first sync by *downloading* from the remote.
- Don't edit the same file on two devices without syncing first.
- The `.obsidian/` folder holds settings and plugins: decide whether to sync it (convenient) or exclude it (avoids conflicts between different plugin versions).

> **To verify:** the exclusion options and conflict-resolution mode in the plugin version you use.
