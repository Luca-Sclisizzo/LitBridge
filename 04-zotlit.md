# 4. ZotLit: connecting Zotero to Obsidian

ZotLit is an Obsidian plugin (with a Zotero-side component) that brings references, notes and PDF annotations into the vault.

## Components

| Where | What |
|-------|------|
| Obsidian | **ZotLit** plugin |
| Zotero | **ZotLit** plugin (xpi), required for the two apps to communicate |
| Zotero (recommended) | **Better BibTeX**, for stable citation keys |

## Installation (general outline)

1. Install the ZotLit plugin in Obsidian (*Community plugins*).
2. Install the ZotLit `.xpi` in Zotero (*Tools → Plugins → gear icon → Install Plugin From File*).
3. Restart Zotero and keep Zotero **open** while using ZotLit.
4. In Obsidian, in the ZotLit settings, set the **Zotero data folder** and the **vault folder** where reading notes are created.

## Workflow

1. Add the paper to Zotero and annotate it (highlights, comments).
2. In Obsidian, open the command palette and look for the ZotLit command to open the paper or create the reading note.
3. The note is created in the vault with metadata and annotations; from there the Nutstore Sync plugin takes care of syncing it.

## What syncs and how

```
PDFs and attachments → Zotero → WebDAV (Nutstore)
Reading notes        → Obsidian vault → Nutstore Sync (Nutstore)
Metadata             → Zotero → zotero.org account
```

> **To verify:** command names, notes folder and ZotLit template as configured in your vault.
