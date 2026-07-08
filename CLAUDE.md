# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A VS Code **color theme extension** — no runtime source code. It contributes two themes, `Scriptorium Light` and `Scriptorium Dark`, adapted from the Obsidian theme [ouatis/obsidian-scriptorium](https://github.com/ouatis/obsidian-scriptorium). All behavior lives in declarative JSON.

## Commands

```bash
npm install          # installs @vscode/vsce (the only dependency)
npm run validate     # parses package.json + both theme files; prints "JSON OK" on success
npm run package      # builds the .vsix with vsce
code --install-extension ./scriptorium-vscode-theme-<version>.vsix   # install locally to test
```

There is no test suite or linter beyond `npm run validate` (a JSON parse check). Run it after editing any theme file — a malformed JSON is the most common breaking error and VS Code will silently fail to load the theme.

## Structure

- `package.json` — extension manifest. `contributes.themes[]` maps each theme label + `uiTheme` (`vs` for light, `vs-dark` for dark) to its JSON path. Bump `version` here before packaging.
- `themes/scriptorium-light-color-theme.json` and `themes/scriptorium-dark-color-theme.json` — the actual themes. The two files are structurally parallel (same keys, same section ordering); a change to one almost always needs the mirror edit in the other.

## Theme file anatomy

Each theme JSON has three coloring sections, and edits usually touch more than one to stay consistent:

- `colors` — the VS Code **workbench** UI (editor, sidebar, tabs, terminal, git decorations, etc.), keyed by VS Code's [color reference](https://code.visualstudio.com/api/references/theme-color) IDs.
- `tokenColors` — **TextMate** scopes for classic syntax highlighting (`comment`, `keyword`, `string`, `entity.name.function`, …).
- `semanticTokenColors` — **semantic highlighting** overrides (`semanticHighlighting: true` is set), which take precedence over `tokenColors` in languages with a semantic provider. Keep these in sync with `tokenColors` so both highlighting paths look the same (e.g. `keyword` is the orange accent in both).

## Shared palette

Both themes draw from the same warm, restrained palette; only the neutral base flips between light and dark:

- Orange accent (`#c55212`) — keywords, links, cursor, active borders, buttons. The theme's signature color.
- Muted green (`#8eba8e` / `#3f6b40`) — strings, types/classes, added-git, secondary accents.
- Amber (`#f0b95a`) — numbers, constants, warnings, find matches.
- Red (`#d66654`) — errors, deletions, invalid.
- Dark base: `editor.background` `#201c13`, `foreground` `#fcf8ef`. Light base: `editor.background` `#ead8bf`, `foreground` `#21160f`.

When adding a color, reuse an existing hex from this palette rather than introducing a new one; the design goal is low-contrast, paper-toned quiet.
