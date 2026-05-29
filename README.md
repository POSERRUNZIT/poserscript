# POSERSCRIPT

> Paste a script. Run it. Done.

A lightweight desktop app to paste and run scripts locally — bash, python, node, powershell. Dark terminal aesthetic.

---

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Run in development
```bash
npm start
```

---

## Build for distribution

### Windows (.exe)
```bash
npm run build:win
```

Built files land in `dist/`:
- `POSERSCRIPT 1.0.0.exe` — portable, no install required
- `POSERSCRIPT Setup 1.0.0.exe` — NSIS installer

---

## Project structure

```
poserscript/
├── main.js       # Electron main process — window, IPC, script runner
├── preload.js    # Secure bridge between renderer and main
├── index.html    # Full UI — editor + output terminal
├── package.json
└── README.md
```

---

## How it works

1. User pastes a script into the editor
2. Selects a language (or leaves on auto-detect)
3. Hits **run** — the script is written to a temp file and executed via `child_process.spawn`
4. stdout/stderr stream live into the output terminal
5. User can **kill** the process at any time
6. Output can be saved to a `.txt` file

---

## Supported languages

| Language   | Auto-detect signal              |
|------------|---------------------------------|
| bash       | `#!/bin/bash` shebang or default|
| python     | `#!/usr/bin/env python` or `import`, `def`, `print()` |
| node.js    | `#!/usr/bin/env node` or `const`, `let`, `console.log` |
| powershell | `param(`, `Write-Host`, `$PSVersionTable` |
