# trreadmeder

Most AI-generated READMEs drift into marketing fluff, invent CLI flags that do not exist, or drop essential build and contribution details. `trreadmeder` is a single-file agent skill (`SKILL.md`) that generates and updates `README.md` files in a deterministic, pragmatic technical style—focused on local execution, minimal dependencies, reproducible builds, and a standardized `Contributing` workflow.

## Why not generic prompts or template generators?

Ad-hoc prompts produce inconsistent headings and often hallucinate version numbers, packages, or screenshots, while static templates leave behind placeholder boilerplate. `trreadmeder` instructs the agent to inspect the actual repository first, match one of four project archetypes, and run verification checks so every command, path, and license in `README.md` reflects the real codebase.

## Key Features

- **Fact-first repository inspection**: Reads `Makefile`, build manifests, CLI flags, XDG paths, and `LICENSE` before writing a single line.
- **Four project archetypes**: Tailors sections for CLI/TUI utilities, Desktop/GTK4 apps, Self-hosted/Tapp services, or Static/Web clients.
- **Strict English technical tone**: Concise, dependency-aware documentation without marketing filler.
- **Built-in validation checks**: Verifies required sections, absence of leaked secrets or `/home/<user>` paths, real file references, and `Makefile` targets.
- **Zero dependencies**: Plain Markdown (`SKILL.md`), no scripts, build tools, or external runtimes required.

## Quick Start

Install the skill into your agent's skills directory (for example, `~/.gemini/skills/trreadmeder/`):

```sh
mkdir -p ~/.gemini/skills/trreadmeder
cp SKILL.md ~/.gemini/skills/trreadmeder/SKILL.md
```

Then ask your agent to generate or update a project's `README.md` using `trreadmeder`. See [Requirements](#requirements) and [How it works](#how-it-works) for details.

## Requirements

- An AI coding agent or CLI that supports `SKILL.md` skill definitions.
- Standard POSIX shell tools (`ls`, `find`, `grep`, `head`) for the repository inspection and validation steps.

## How it works

`SKILL.md` defines a four-step workflow:

1. **Collect facts from the repository**: Inspects the directory tree, build files (`Makefile`, `CMakeLists.txt`, `go.mod`, `Cargo.toml`, `package.json`, `Dockerfile`, `*.service`), CLI/config patterns, and `LICENSE`.
2. **Select the project archetype**: Chooses between **CLI / TUI**, **Desktop / GTK4**, **Self-hosted / Tapp**, or **Web / Static** to include the appropriate sections (`## Usage`, `## Configuration`, `## systemd`, `## Docker`, etc.).
3. **Assemble `README.md` in English**: Orders sections consistently from the hook and `## Why not ...?` through `## Key Features`, `## Quick Start`, `## Requirements`, `## Build`, `## Project layout`, `## Contributing`, and `## License`.
4. **Validate the output**: Runs `grep`, `ls`, and `make -n` checks to confirm required headings (`TSkRun` in `## Contributing`), no leaked tokens or private paths, and valid file/target references.

## Project layout

- `SKILL.md` — Skill instructions, section structure, validation commands, and example output.
- `LICENSE` — Apache License 2.0.

## Contributing

Contributions are welcome. This repository does not include harness-specific folders.

### AI-Assisted Contributions

AI assistance is accepted only when you use the `TSkRun` skill from [https://github.com/Traliran/tskrun](https://github.com/Traliran/tskrun). Changes made with AI without following `TSkRun` will not be accepted.

In the pull request description, the **very first line** (right after the title/heading) must state that the patch was made with AI, followed by the `TSkRun` task report(s) (each strictly under 1000 tokens). If there were multiple AI tasks or runs, include **all** of them.

### Human Contributions

If a human wrote the patch, state that on the **first line after the heading** in the pull request description, followed by a description from the human author. There are no strict formatting rules for human descriptions beyond that first line.

## License

Apache License 2.0 (Apache-2.0). See [LICENSE](LICENSE) for the full text.
