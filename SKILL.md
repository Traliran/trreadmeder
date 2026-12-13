---
name: trreadmeder
description: Generate and update README.md in Traliran's signature style (pragmatic technical English, focus on locality and minimal dependencies, reproducible builds, and the mandatory Contributing section with TSkRun).
---

# trreadmeder

A skill for deterministically creating and updating `README.md` in the style of Traliran's repositories.

## When to use this skill

Use this skill if:
- You need to write a `README.md` from scratch for a new project (CLI, TUI, GUI/GTK4, Go/Docker service, static web app).
- You need to bring an existing `README.md` into a consistent authorial style before publishing to `/rep/pub`.
- The user explicitly mentions `trreadmeder` or asks to format documentation "in my style".

Do not use this skill for:
- Editing code, `Makefile`, `LICENSE`, or project source files (this skill is only responsible for `README.md`).
- Writing internal notes or private documentation not intended for publication.

## Step-by-step process

### Step 1. Gather facts from the repository (no guessing)

Inspect the project root so that all build commands, paths, flags, versions, and license in `README.md` match the actual code:

```sh
ls -la
find . -maxdepth 3 -not -path '*/.*'
```

Check key files if present in the project:
- Build and dependencies: `Makefile`, `CMakeLists.txt`, `go.mod`, `Cargo.toml`, `package.json`, `Dockerfile`, `*.service`.
- Entry point, CLI flags, configs, and XDG paths:

```sh
grep -rnE "(--help|getopt|flag\.|XDG_CONFIG_HOME|XDG_CACHE_HOME|config\.json|config\.conf)" .
```

- License (to specify the exact license type rather than guessing):

```sh
head -n 20 LICENSE LICENSES/* 2>/dev/null || true
```

Rule: if the project lacks data on screenshots, URLs, or versions, do not invent them. Ask the user or omit the optional element.

### Step 2. Determine the project archetype

Choose one of the four profiles based on the repository structure:
1. **CLI / TUI utility** (C11, POSIX, `Makefile`): add `## Usage` with a table of flags/modes, an example output (` ```console `), and a `## How it works` section.
2. **Desktop / GTK4 application** (`Makefile`, XDG configs): add `## First run`, `## Configuration` (XDG paths and `chmod 600`), and if `--fast`/quick launch is available — hotkey binding examples (GNOME, KDE, Hyprland, Sway).
3. **Self-hosted / Tapp service** (Go, `Dockerfile`, `.service`): if this is a personal homelab project with `"Tapp"` in the name, add a Tapp disclaimer; describe `config.example.json`, `## systemd`, and `## Docker` (with `:Z` flags for SELinux).
4. **Web / Static client** (`index.html`, Docker/static server): provide a live link (if available), running via `python3 -m http.server 8080` and Docker, as well as a privacy section (BYOK, local storage without a backend).

### Step 3. Assemble the `README.md` structure

The language of `README.md` is **strictly English** (unless the user explicitly requested otherwise). The tone is direct, technical, without marketing fluff, emphasizing minimalism, speed, privacy, and the absence of heavy runtimes.

Structure the sections strictly in the following order:

1. **Title and introduction (Hook + Stack + Version)**
   - `# <Project Name>`
   - Optional: `**Current version:** <X.Y.Z>` (only if the version is confirmed in code/tags) and/or a license badge.
   - 2–4 sentences following the pattern: *"Most tools force you to pull in X (Electron / browser / Docker stack) for a simple task Y. `<Project>` is a <app type> built with <stack> that does <core value> locally and without extra dependencies."*
   - Screenshots `<img width="..." height="..." alt="..." src="..." />` — only if the user provided real links.

2. **`## Why not <Alternative A> / <Alternative B>?`** *(skipped only for compact Tapp projects)*
   - 1 short paragraph: a concrete, fact-based comparison with 2–3 popular alternatives (extra runtime, RAM usage, dependency chain) against the current project's approach (native binary, plain text/Git, static files).

3. **`## Key Features`**
   - 4–5 short bullets with bolded key takeaways (a concise summary before `Quick Start`).

4. **`## Quick Start`**
   - A minimal block of commands to get started in 30 seconds (`make && ./<bin>` or `git clone ...`).
   - For CLI tools — an example of real output in a ` ```console ` block.
   - An anchor link to detailed build instructions and dependencies below (e.g., `[Requirements](#requirements)`).

5. **`## Features`** *(if extended details beyond `Key Features` are needed)*
   - Full list of capabilities without repeating phrasing word-for-word.

6. **`## Requirements` (or `## Dependencies`) and `## Build` (or `## Build & Run`)**
   - Explicit list of dependencies.
   - Package installation commands for **Fedora** (`dnf`), **Debian / Ubuntu** (`apt`), and **Arch Linux** (`pacman`) — either in separate ` ```sh ` blocks or a `| Distro | Command |` table.
   - Build, run, `sudo make install`, and `sudo make uninstall` / `make clean` commands.

7. **Profile-specific sections** (according to the archetype from Step 2)
   - `## Configuration`, `## Usage`, `## How it works`, `## systemd`, `## Docker`.
   - All example configs must use only dummy values (`change-me`, `token_xxx`, `https://example.com`) and include a reminder about `chmod 600` for files with passwords/tokens.

8. **`## Project layout`** *(recommended for multi-file projects)*
   - A tree or list of key files with one-line descriptions, verified against actual `find` output.

9. **`## Contributing`** *(mandatory standardized block)*
   Insert verbatim:

   ```markdown
   ## Contributing

   Contributions are welcome. This repository does not include harness-specific folders.

   ### AI-Assisted Contributions

   AI assistance is accepted only when you use the `TSkRun` skill from [https://github.com/Traliran/tskrun](https://github.com/Traliran/tskrun). Changes made with AI without following `TSkRun` will not be accepted.

   In the pull request description, the **very first line** (right after the title/heading) must state that the patch was made with AI, followed by the `TSkRun` task report(s) (each strictly under 1000 tokens). If there were multiple AI tasks or runs, include **all** of them.

   ### Human Contributions

   If a human wrote the patch, state that on the **first line after the heading** in the pull request description, followed by a description from the human author. There are no strict formatting rules for human descriptions beyond that first line.
   ```

   For Tapp projects, wrap this block with a note that the project was created for a personal homelab, PRs are accepted only when following the same rules, and for suggestions it is better to open an Issue.

10. **`## License`**
    - Exact license name from `LICENSE` / `LICENSES/` and a link to the license file in the repository.

### Step 4. Final write and validation

Write `README.md` to the root of the target repository and run all mandatory checks from the section below.

## Mandatory checks and commands

After creating or updating `README.md`, run the following checks:

1. **Verify mandatory sections and presence of the `TSkRun` block:**

```sh
grep -nE "^## " README.md
grep -n "TSkRun" README.md
```

Expected result: `## Key Features` (or `## Features`), `## Quick Start`, `## Contributing`, and `## License` are present, and `TSkRun` is found in `## Contributing`.

2. **Verify no secrets, real tokens, or private paths:**

```sh
grep -rnE "(ghp_|sk-|AIza|memos_pat_[a-zA-Z0-9]{10,}|/home/[a-zA-Z0-9_-]+)" README.md || true
```

Expected result: empty output (all paths use `~/` or `$XDG_*`, all tokens are replaced with `xxx` / `change-me`).

3. **Verify internal anchors and referenced files:**

```sh
ls -1
```

Make sure every file listed in `## Project layout` and `## License` (e.g., `Makefile`, `LICENSE`, `config.example.json`) actually exists in the repository.

4. **Verify build commands (if the project compiles locally):**

```sh
make -n 2>/dev/null || true
```

Make sure the targets (`make`, `make install`, `make clean`) described in `## Quick Start` and `## Build` are actually defined in `Makefile`.

## Pitfalls and constraints

- **Fabricated facts:** never invent CLI flags, `Makefile` targets, distro packages, version numbers, or screenshot URLs that are not in the repository or the user's request.
- **Secret leaks:** when documenting configs, never copy real keys, passwords, private IPs/domains, or local paths like `/home/username/...` — use `~`, `$XDG_CONFIG_HOME`, `example.com`, and `change-me`.
- **Missing `Contributing` block:** omitting the exact section about `TSkRun` and the first line of the PR description breaks the consistent standard of all the author's public repositories.
- **Language mixing:** `README.md` must be in English, even if the task is given in Russian.
- **Unverified commands:** commands for Arch / Debian / Fedora and `docker run` must match the actual binary names, dependencies, and ports of the project.

## Input and output examples

### Example 1: Input (new CLI tool in C11)

Request and facts from the repository:
- Project: `portwatch` — single-file C11 utility (`portwatch.c`, `Makefile`, `LICENSE` = GPL-3.0-or-later).
- Purpose: shows open TCP/UDP ports from `/proc/net/tcp*` without `ss`/`lsof`/`netstat` or external libraries.
- Flags in code: `--tcp`, `--udp`, `--json`, `-h, --help`.

### Example 1: Output (excerpt of generated `README.md`)

````markdown
# portwatch

Checking listening sockets shouldn't require a sprawling networking suite or
Python scripts. portwatch is a single-file POSIX C11 socket inspector that reads
`/proc/net/tcp` and `/proc/net/udp` directly — zero dependencies beyond libc.

## Why not ss / netstat / lsof?

`lsof` walks every file descriptor across `/proc`, and `net-tools` pulls legacy
baggage. portwatch compiles from one C11 file into a small static-friendly
binary with no runtime dependencies and predictable output.

## Key Features

- **Direct `/proc/net` parsing** for IPv4/IPv6 TCP and UDP sockets.
- **Three output modes**: human-readable table, `--tcp` / `--udp` filters, and `--json`.
- **Zero external dependencies**: standard C library only.

## Quick Start

```sh
make
./portwatch --tcp
```

## Requirements

- Linux (`/proc/net/tcp`, `/proc/net/udp`)
- A C11 compiler (`gcc` or `clang`) and `make`

## Build

```sh
make
sudo make install   # optional: /usr/local/bin/portwatch
make clean
```

## Usage

```console
portwatch [OPTIONS]
```

| Option | Description |
| --- | --- |
| `--tcp` | Show TCP sockets only |
| `--udp` | Show UDP sockets only |
| `--json` | Output results as JSON |
| `-h, --help` | Show help and exit |

## Contributing

Contributions are welcome. This repository does not include harness-specific folders.

### AI-Assisted Contributions

AI assistance is accepted only when you use the `TSkRun` skill from [https://github.com/Traliran/tskrun](https://github.com/Traliran/tskrun). Changes made with AI without following `TSkRun` will not be accepted.

In the pull request description, the **very first line** (right after the title/heading) must state that the patch was made with AI, followed by the `TSkRun` task report(s) (each strictly under 1000 tokens). If there were multiple AI tasks or runs, include **all** of them.

### Human Contributions

If a human wrote the patch, state that on the **first line after the heading** in the pull request description, followed by a description from the human author. There are no strict formatting rules for human descriptions beyond that first line.

## License

GNU General Public License v3.0 or later (GPL-3.0-or-later). See `LICENSE` for the full text.
````
