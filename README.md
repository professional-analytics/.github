# professional-analytics (.github repo)

[![Version](https://img.shields.io/badge/version-v0.2.2-blue)](https://github.com/professional-analytics/.github/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://opensource.org/license/MIT)
[![Check Links](https://github.com/professional-analytics/.github/actions/workflows/links.yml/badge.svg)](https://github.com/professional-analytics/.github/actions/workflows/links.yml)
[![Dependabot](https://img.shields.io/badge/Dependabot-enabled-brightgreen.svg)](https://github.com/professional-analytics/.github/security)

<img
src="docs/images/professional-analytics-avatar.png"
alt="Professional Analytics logo" width="110">

> Organization defaults and profile for the **professional-analytics** GitHub organization.

This is the organization's special `.github` repository.
It holds the public org profile and the
community-health files GitHub applies to every repo in
the org that doesn't provide its own.

## Repository Contents

- `profile/README.md` - public landing page shown at `github.com/professional-analytics`
- `docs/images/` - org avatar and profile banner
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md` - org-wide community health defaults
- `.github/dependabot.yml` - org default Dependabot configuration
- baseline config (`.editorconfig`, `.gitattributes`, `.gitignore`, linting)

## Images

| File | Use |
| --------------------------------------- | -------------------------------------------------------- |
| `docs/images/professional-analytics-avatar.png` | Org avatar (512 x 512): upload in **Settings > Profile** |
| `docs/images/professional-analytics-banner.svg` | Animated profile banner (respects reduced motion) |
| `docs/images/professional-analytics-banner.png` | Static banner for slides and social previews |

Edit the `.svg` files; regenerate the PNGs with:

```shell
uv run --with resvg-py python -c "import resvg_py, pathlib; [pathlib.Path(f'docs/images/{n}.png').write_bytes(bytes(resvg_py.svg_to_bytes(svg_path=f'docs/images/{n}.svg', width=w))) for n, w in [('professional-analytics-avatar', 512), ('professional-analytics-banner', 1280)]]"
```

## Lint and Save Changes

```shell
npx markdownlint-cli2 --fix

git add .
git commit -m "update"
git push -u origin main
```

## Conventions

Every supporting file documents its own purpose and decisions inline;
the reason for each decision lives in the associated file.

## Optional: Add Google Analytics (Page View Data)

To add page view data, see [SET-UP-GOOGLE-ANALYTICS](<[./SET-UP-GOOGLE-ANALYTICS.md](https://github.com/professional-analytics/.github/blob/main/SET-UP-GOOGLE-ANALYTICS.md)>).

## Optional: Add Integrated AI Assistant

To add an integrated AI assistant,
see [SET-UP-INTEGRATED-AI](<[./SET-UP-INTEGRATED-AI.md](https://github.com/professional-analytics/.github/blob/main/SET-UP-INTEGRATED-AI.md)>).

## Annotations

[.annotations/annotations.md](./.annotations/annotations.md)

## License

[MIT](./LICENSE)
