# Tabby Windy Quick Commands

A modern local quick command management plugin for [Tabby](https://tabby.sh/) terminal. Supports Indonesian, English, and Chinese.

Adds a quick command button to the top-right of Tabby, expanding a drawer from the right side for managing, searching, and running frequently used terminal commands. Supports shortcuts, multi-session sending, line-by-line execution, output triggers, and command library import/export.

> Not thoroughly tested — just felt there was no good-looking quick command plugin, so AI-assisted wrote one. There may still be plenty of bugs and overlooked cases, bear with me 🫨 Feel free to open an issue; will improve over time~

## Links

- GitHub repo: [bianvigano/tabby-windy-quick-commands](https://github.com/bianvigano/tabby-windy-quick-commands)
- Issues: [GitHub Issues](https://github.com/bianvigano/tabby-windy-quick-commands/issues)
- Original upstream: [windyy0/tabby-windy-quick-commands](https://github.com/windyy0/tabby-windy-quick-commands)

## Screenshot

### Preview

![Quick Commands UI](https://raw.githubusercontent.com/windyy0/tabby-windy-quick-commands/main/docs/images/overview.png)

## Features

- Toggle drawer via toolbar button or shortcut
- Search, create, edit, delete, duplicate, favorite, and pin commands
- Record shortcuts for individual commands
- Two execution modes: paste (whole command) and line-by-line
- Output triggers can run after the entire command or bind to specific lines in line-by-line mode
- Send to current terminal or broadcast to all open terminal sessions
- Import/export command library and plugin configuration
- Auto-switch between Chinese, English, and Indonesian interface

## Installation

### From Tabby Plugin Manager

After publishing to npm, open `Settings -> Plugins` in Tabby and search:

```text
windy-quick-commands
```

Restart Tabby after installation.

### From Source

Clone and build:

```bash
npm ci
npm run build
```

Then copy to Tabby plugins directory:

```bash
cp -r dist/ ~/.config/tabby/plugins/node_modules/tabby-windy-quick-commands/
cp package.json ~/.config/tabby/plugins/node_modules/tabby-windy-quick-commands/
```

Restart Tabby.

> On Windows, the repo provides a PowerShell install script: `npm run install:tabby`

## Usage

Click the Quick Commands button in the top-right of Tabby to open the drawer. You can configure a global toggle shortcut in `Settings -> Shortcuts` by searching "Quick Commands" or "快速命令".

### Output Triggers

The flow: match condition → success/error match → rule → action → post-match flow → timeout action

Output triggers wait for the terminal to output specific content before deciding whether to continue. Useful for login prompts, build completions, deployment results, etc.

1. Add a rule in the command's "Output Triggers" section.
2. Choose trigger time: after the whole command, or after a specific line in line-by-line mode.
3. Fill in "Success Match" or "Error Match", using plain text or regex.
4. Set success/error actions, "After-match flow", and timeout duration; a separate "On Timeout" action runs when waiting expires.

Success and error matches can each choose: do nothing, send a custom command, or run an existing command. After the action completes, the unified "After-match flow" takes over:
- Whole-command rule: continue to next rule, or stop automation for this session.
- Line-specific rule: continue to next rule, skip remaining rules for this line and continue to next line, or stop remaining line-by-line execution.

> Multiple rules under the same trigger time run in order. Output is matched independently per session when sending to multiple terminals.

Works with various color themes.

## Development

### Prerequisites

- [Tabby](https://tabby.sh/) — install Tabby client; use latest stable.
- [Tabby Releases](https://github.com/Eugeny/tabby/releases/latest) — download packages and release notes.
- [Node.js](https://nodejs.org/) — Node.js 18+, npm included.
- [Git](https://git-scm.com/) — for cloning and version control.
- [PowerShell 7](https://learn.microsoft.com/powershell/) — needed for Windows install/restart scripts (`pwsh`); build and test don't require Windows.
- Optional: [VS Code](https://code.visualstudio.com/) with TypeScript support.
- [NPM account](https://www.npmjs.com).

> Tabby currently depends on Angular 15, so this project uses compatible TypeScript 4.9. VS Code/Cursor is configured to use the workspace version in `node_modules/typescript`. If your editor shows deprecation warnings from a newer TypeScript, reload the window or run `TypeScript: Restart TS Server`.

### Local Setup

Install dependencies and build:

```bash
npm ci
npm run build
```

> Use `npm ci` when lockfile is available; fall back to `npm install` if needed.

Run tests and build:

```bash
npm test
npm run build
```

Install to local Tabby and restart (Windows):

```powershell
npm run install:tabby:restart
```

**To uninstall, click Uninstall in the Tabby Plugin Manager.**

---

Tabby Development Resources:

- [Tabby Source](https://github.com/Eugeny/tabby)
- [Tabby Plugin API Docs](https://docs.tabby.sh/)
- [Tabby HACKING.md](https://github.com/Eugeny/tabby/blob/master/HACKING.md)
- [Tabby Core API](https://docs.tabby.sh/classes/LocaleService.html)

Common commands:

| Command                          | Description                              |
| -------------------------------- | ---------------------------------------- |
| `npm run typecheck`             | Check TypeScript types                   |
| `npm test`                      | Compile and run tests                    |
| `npm run clean`                 | Clean `dist` and `dist-tests`           |
| `npm run build`                 | Clean and build `dist`                  |
| `npm run watch`                 | Watch source changes and rebuild         |
| `npm run install:tabby`         | Build and install to local Tabby         |
| `npm run install:tabby:restart` | Build, install, and restart Tabby        |
| `npm run publish:check`         | Full pre-publish check and npm preview   |
| `npm pack`                      | Generate local npm package               |
| `npm run clean:pack`            | Clean local `.tgz` packages             |

Plugin entry point is `dist/index.js`. `dist` is not committed to Git — it's generated during build and npm publish.

## Publishing to npm

> Publish with package name prefix "tabby-" and the `tabby-plugin` keyword to appear in Tabby's plugin manager.

Publishing workflow:

```
1. npm login
2. npm whoami
3. Bump version, pick one:
  npm version patch --no-git-tag-version  # 1.0.0 -> 1.0.1 (bug fixes, small changes)
  npm version minor --no-git-tag-version  # 1.0.0 -> 1.1.0 (new features, minor version)
  npm version major --no-git-tag-version  # 1.0.0 -> 2.0.0 (breaking changes, major version)
4. npm run publish:check  # pre-publish check
5. npm publish
```

Verify package name availability. If it returns `E404`, the name is available on npm (may be taken at any time, so re-check before publishing):

```bash
npm view tabby-windy-quick-commands
```

## i18n

The plugin auto-detects language from Tabby locale:

| Locale | Language |
|--------|----------|
| `zh` / `zh-CN` | Chinese (source/default) |
| `id` / `id-ID` | Indonesian |
| Others | English |

To add or edit translations, modify `src/translations.ts`:

- `englishPhrases` — Chinese → English
- `indonesianPhrases` — Chinese → Indonesian

Then rebuild: `npm run build`

## License

This project is licensed under the [MIT License](./LICENSE).
