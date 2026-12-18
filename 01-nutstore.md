# 1. Nutstore (坚果云)

Nutstore acts as the shared "drive": it hosts both Zotero's attachments and the Obsidian vault, each reached through WebDAV.

## Third-party app password

Zotero and the Obsidian plugin do **not** use your account password, but a dedicated one.

1. Log in to the Nutstore website (jianguoyun.com).
2. Go to **Account Info → Security Options → Third-party App Management**.
3. Generate a new app password (one for Zotero, one for Obsidian, so each can be revoked separately).
4. Copy it right away: it is not shown again.

## WebDAV parameters

| Field | Value |
|-------|-------|
| Server | `https://dav.jianguoyun.com/dav/` |
| Username | your Nutstore account email |
| Password | the app password generated above |

## Suggested folder layout

Keep separate folders for the two uses:

```
Nutstore/
├── zotero/          # Zotero attachments
└── obsidian-vault/  # Obsidian vault
```

> **To verify:** the actual folder names in your account. Adapt the layout above to yours.

## Notes

- The free plan has traffic and WebDAV request limits: check the current ones on the website, as they change.
- Avoid syncing the same folder with two different mechanisms (e.g. the Nutstore desktop client **and** a WebDAV plugin on the same vault): it is the most common cause of duplicates and conflicts.
