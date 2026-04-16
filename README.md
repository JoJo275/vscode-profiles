# vscode-profiles

A curated collection of VS Code profiles for different development workflows. Each profile includes editor settings, recommended extensions, and metadata — ready to import and use.

## Why?

VS Code Profiles let you switch between tailored editor configurations instantly. This repo organizes profiles by category so you can pick the right setup for the job and share it with your team.

## Repository Layout

Each profile is versioned — `v1.0/` contains the stable release and `v2.0/` is the next iteration.

```
vscode-profiles/
├── README.md
├── LICENSE
└── profiles/
    ├── web-dev/
    │   ├── minimal/
    │   │   ├── v1.0/
    │   │   │   ├── .vscode/
    │   │   │   │   ├── settings.json
    │   │   │   │   └── extensions.json
    │   │   │   ├── README.md
    │   │   │   └── profile.json
    │   │   └── v2.0/
    │   │       ├── .vscode/
    │   │       │   ├── settings.json
    │   │       │   └── extensions.json
    │   │       ├── README.md
    │   │       └── profile.json
    │   ├── full-stack/
    │   │   ├── v1.0/
    │   │   │   └── ...
    │   │   └── v2.0/
    │   │       └── ...
    │   └── experimental/
    │       ├── v1.0/
    │       │   └── ...
    │       └── v2.0/
    │           └── ...
    ├── python-dev/
    │   ├── minimal/
    │   │   ├── v1.0/
    │   │   │   └── ...
    │   │   └── v2.0/
    │   │       └── ...
    │   ├── strict/
    │   │   ├── v1.0/
    │   │   │   └── ...
    │   │   └── v2.0/
    │   │       └── ...
    │   ├── game-dev/
    │   │   ├── v1.0/
    │   │   │   └── ...
    │   │   └── v2.0/
    │   │       └── ...
    │   └── testing-heavy/
    │       ├── v1.0/
    │       │   └── ...
    │       └── v2.0/
    │           └── ...
    └── docs/
        ├── writer/
        │   ├── v1.0/
        │   │   └── ...
        │   └── v2.0/
        │       └── ...
        ├── markdown-heavy/
        │   ├── v1.0/
        │   │   └── ...
        │   └── v2.0/
        │       └── ...
        └── docs-site/
            ├── v1.0/
            │   └── ...
            └── v2.0/
                └── ...
```

Each version directory (`v1.0/`, `v2.0/`, etc.) contains:

```
vX.0/
├── .vscode/
│   ├── settings.json
│   └── extensions.json
├── README.md
└── profile.json
```

## Profiles

### Web Dev

| Profile | Versions | Description | Tags |
|---------|----------|-------------|------|
| minimal | [v1.0](profiles/web-dev/minimal/v1.0/) · [v2.0](profiles/web-dev/minimal/v2.0/) | Lightweight web dev with Prettier and ESLint | `web` `minimal` `lightweight` |
| full-stack | [v1.0](profiles/web-dev/full-stack/v1.0/) · [v2.0](profiles/web-dev/full-stack/v2.0/) | Balanced profile with Prettier, ESLint, Tailwind, and Python | `web` `full-stack` `balanced` |
| experimental | [v1.0](profiles/web-dev/experimental/v1.0/) · [v2.0](profiles/web-dev/experimental/v2.0/) | Bleeding-edge with AI tooling, Biome, and Vitest | `web` `experimental` `ai` |

### Python Dev

| Profile | Versions | Description | Tags |
|---------|----------|-------------|------|
| minimal | [v1.0](profiles/python-dev/minimal/v1.0/) · [v2.0](profiles/python-dev/minimal/v2.0/) | Core Python support with Black formatting | `python` `minimal` `lightweight` |
| strict | [v1.0](profiles/python-dev/strict/v1.0/) · [v2.0](profiles/python-dev/strict/v2.0/) | Strict type checking with mypy, Pylint, and Ruff | `python` `strict` `type-safe` |
| game-dev | [v1.0](profiles/python-dev/game-dev/v1.0/) · [v2.0](profiles/python-dev/game-dev/v2.0/) | Pygame and Godot scripting setup | `python` `game-dev` `pygame` |
| testing-heavy | [v1.0](profiles/python-dev/testing-heavy/v1.0/) · [v2.0](profiles/python-dev/testing-heavy/v2.0/) | Test-driven with pytest and coverage gutters | `python` `testing` `pytest` |

### Docs

| Profile | Versions | Description | Tags |
|---------|----------|-------------|------|
| writer | [v1.0](profiles/docs/writer/v1.0/) · [v2.0](profiles/docs/writer/v2.0/) | Distraction-free writing with spell checking | `docs` `writing` `distraction-free` |
| markdown-heavy | [v1.0](profiles/docs/markdown-heavy/v1.0/) · [v2.0](profiles/docs/markdown-heavy/v2.0/) | Markdown linting with Mermaid diagram support | `docs` `markdown` `diagrams` |
| docs-site | [v1.0](profiles/docs/docs-site/v1.0/) · [v2.0](profiles/docs/docs-site/v2.0/) | Static doc site with Live Server previews | `docs` `site` `live-server` |

## File Templates

### `profile.json`

```json
{
  "name": "Category - Profile Name",
  "slug": "profile-slug",
  "version": "1.0",
  "description": "Short description of the profile's purpose and key tools.",
  "tags": ["category", "tag1", "tag2"],
  "theme": "preferred-color-theme"
}
```

### `.vscode/settings.json`

```json
{
  "editor.tabSize": 2,
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "your.default.formatter",
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true
}
```

### `.vscode/extensions.json`

```json
{
  "recommendations": [
    "publisher.extension-id"
  ]
}
```

### `README.md` (per version)

```markdown
# Category - Profile Name (vX.0)

## Overview
Brief description of the profile and what changed in this version.

## Included Extensions
| Extension | Purpose |
|-----------|---------|
| Extension Name | What it does |

## Settings Highlights
- **Key Setting:** Value

## Usage
1. Import the profile via **File > Preferences > Profiles > Import Profile...**
2. Select `profile.json` from this directory.
3. Recommended extensions will be prompted for installation.

## Tags
`tag1` · `tag2` · `tag3`
```

## How to Use

1. Clone this repo
2. Open VS Code and go to **File > Preferences > Profiles > Import Profile...**
3. Navigate to the desired profile and version directory (e.g. `profiles/web-dev/minimal/v1.0/`)
4. Select `profile.json`
5. VS Code will apply the settings and prompt you to install recommended extensions

## Contributing

To add a new profile:

1. Create a new directory under the appropriate category in `profiles/`
2. Add a version directory (e.g. `v1.0/`) inside it
3. Add `.vscode/settings.json`, `.vscode/extensions.json`, `profile.json`, and `README.md` inside the version directory
4. Follow the templates above for consistent formatting
5. To release a new version, create a new version directory (e.g. `v2.0/`) alongside the existing one

## License

See [LICENSE](LICENSE) for details.
