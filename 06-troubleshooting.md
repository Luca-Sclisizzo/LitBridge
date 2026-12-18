# 6. Troubleshooting

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Zotero: *Verify Server* fails | Account password used instead of the app password; `zotero` folder missing | Regenerate the app password; create the folder on Nutstore |
| Zotero: attachments not downloaded on another device | WebDAV not configured on that device | Repeat the setup in *Settings → Sync* |
| Obsidian: authentication error | Wrong or revoked app password | Generate a new one on Nutstore and update the plugin |
| Duplicate or conflicting files in the vault | Two sync systems on the same folder | Keep only one sync mechanism for the vault |
| ZotLit can't find data | Zotero is closed, or wrong data path | Open Zotero; check the data folder in ZotLit settings |
| Slow or stuck sync | Nutstore plan request/traffic limits | Retry later; check your plan's limits |

## Backup

Before changing any configuration, copy the vault folder and export your Zotero library (*File → Export Library*).
