# 5. LLM for search and categorization

Goal: improve **search and retrieval** over notes and materials, without relying on a paid API.

## What I use

I use the AI service built into **Nutstore**, which incorporates a chatbot powered by **DeepSeek**. Since my papers' attachments and my Obsidian vault already live on Nutstore, the AI works directly on the same place where my files are synced, with no extra API key or local model to set up.

> **To verify:** the exact name of the Nutstore AI feature, where it is in the app/website, which files it can read, and its usage limits on your plan.

## Division of labor

| Task | Tool |
|------|------|
| Finding notes and materials in the synced files | Nutstore's AI chatbot (DeepSeek) |
| Reading and understanding a paper in depth | a general assistant (e.g. free Claude), used separately |
| First-pass search inside the library | Zotero's built-in full-text search |

## The sandbox of the notes

The "sandbox" is the boundary that decides **which notes the AI can see**. The idea is to keep the AI inside a dedicated area instead of exposing everything.

```
Nutstore/
├── obsidian-vault/
│   ├── literature/   # reading notes created by ZotLit   → inside the sandbox
│   ├── projects/     # working notes                      → inside, if useful
│   └── private/      # unpublished or sensitive material  → OUTSIDE the sandbox
└── zotero/           # raw attachment storage (PDFs)      → not meant to be browsed
```

How it works in practice:

1. **Inside the sandbox**: only the folders that hold reading notes and literature material, which are the ones I want to search and query.
2. **Outside the sandbox**: anything unpublished, sensitive, or not useful for retrieval, kept in separate folders (or a separate vault) that the AI is not pointed at.
3. **Read-only mindset**: the AI is used to find and summarize notes. Edits to the notes stay manual (or go through ZotLit), so the synced files are never rewritten by the chatbot.
4. Because Nutstore syncs the vault, whatever sits in the sandbox folders is what the AI can reach, so the folder structure *is* the access control.

> **To verify:** which folders Nutstore's AI can actually access and whether you can restrict it per folder; if not, the folder split above (or a second vault) is the practical way to enforce the boundary.

## Privacy note

Files queried through a cloud AI service leave your machine. For unpublished or sensitive material (e.g. data from restricted-access cohorts), check the service's data policy first, or keep those notes outside the sandbox.

## Alternative: fully local

If you prefer nothing leaving your computer, a local setup works too: **Ollama** with an embedding model, plus an Obsidian semantic-search plugin such as *Smart Connections*.

## Categorization

A simple, robust idea: use **Zotero tags and collections** as the main taxonomy and mirror it in the YAML properties of Obsidian notes, so search and filters work the same way in both.

Example frontmatter for a reading note:

```yaml
---
citekey: author2024title
tags: [psychosis, genomics, review]
status: to-read   # to-read | reading | read
---
```
