# LitBridge

## My literature management setup

I use Zotero, Obsidian, ZotLit, and Nutstore to collect, organize, sync, and annotate scientific papers.

## Overview

| Tool | Role |
|------|------|
| **Zotero** | Paper library (PDFs + metadata + annotations) |
| **Obsidian** | Reading notes and knowledge base (Markdown files) |
| **ZotLit** | Bridge between the two: brings Zotero notes and annotations into Obsidian |
| **Nutstore (坚果云)** | Cross-device sync via WebDAV |
| **LLM** (optional) | Search and retrieval over notes, see [05-llm.md](05-llm.md) |

![Architecture of the setup](docs/architecture.svg)

Zotero keeps the papers, Obsidian keeps the notes, ZotLit moves notes and annotations from one to the other, and Nutstore syncs both over WebDAV. The Nutstore AI only sees the "sandbox" folders of the vault (see [05-llm.md](05-llm.md)).

## Contents

1. [Nutstore](01-nutstore.md): account, app password, WebDAV
2. [Zotero](02-zotero.md): file syncing over WebDAV
3. [Obsidian](03a-obsidian.md): vault and the Nutstore Sync plugin
4. [Obsidian Notes Style](03b-notes_style.md): note formatting guide, with an optional statistics section for papers tagged `stats` in Zotero.
5. [ZotLit](04-zotlit.md): connecting Zotero to Obsidian
6. [LLM](05-llm.md): search and categorization

## Environment

- Zotero 7
- Obsidian (desktop)
- Nutstore (坚果云) account

> Note: commands and paths are for macOS. Sections marked **To verify** should be checked against your actual settings.
