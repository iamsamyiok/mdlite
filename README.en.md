# MDLite

A minimal Markdown editor for Windows. Pure C + Win32 API + GDI rendering,
a single ~246 KB exe, zero dependencies, ~2-3 MB memory with an empty document.

## Features

- Edit / split / preview views (Ctrl+/)
- Built-in Markdown renderer (no browser engine): GFM tables, task lists,
  footnotes, wiki links with backlinks, knowledge graph
- Full-text search (Ctrl+Shift+F), dark mode, code syntax highlighting
- Built-in mini git engine: history snapshots next to the exe, one-click restore
- AI streaming Q&A and opencode agent calls
- Auto-save with crash recovery, external-change detection, HTML export, print
- Runs under Wine on Linux

## Build & test

```bash
cd mdlite
make        # produces MDLite.exe (MinGW-w64)
make test   # runs parser/renderer tests under Wine
```

Plain `.md` files, no lock-in. Delete the exe to uninstall.
