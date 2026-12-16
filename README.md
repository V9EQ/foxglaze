# Foxglaze

Foxglaze is a command-line tool for installing and switching standalone Firefox themes. Each theme colors the tabs, toolbars, address bar, menus, sidebars, and confirmation dialogs as well as built-in pages such as Settings, Add-ons, and the private new tab. No add-ons are required. The styles do not recolor ordinary websites.

## Themes

| Theme ID | Palette | Preview |
| --- | --- | --- |
| [`arc-dark`](src/foxglaze/themes/arc-dark/palette.css) | Slate gray and Arc blue | [Settings](docs/arc-dark.png) |
| [`absolutely`](src/foxglaze/themes/absolutely/palette.css) | Coal gray and terracotta | [Settings](docs/absolutely.png) |
| [`absolutely-light`](src/foxglaze/themes/absolutely-light/palette.css) | Warm off-white and terracotta | [Settings](docs/absolutely-light.png) |
| [`ayu`](src/foxglaze/themes/ayu/palette.css) | Near-black and amber | [Settings](docs/ayu.png) |
| [`catppuccin`](src/foxglaze/themes/catppuccin/palette.css) | Mocha: dark slate and mauve | [Settings](docs/catppuccin.png) |
| [`catppuccin-light`](src/foxglaze/themes/catppuccin-light/palette.css) | Latte: pale gray and mauve | [Settings](docs/catppuccin-light.png) |
| [`dracula`](src/foxglaze/themes/dracula/palette.css) | Deep gray-violet and bright pink | [Settings](docs/dracula.png) |
| [`github-dark`](src/foxglaze/themes/github-dark/palette.css) | Blue-black and bright blue | [Settings](docs/github-dark.png) |
| [`github-light`](src/foxglaze/themes/github-light/palette.css) | White, cool gray, and saturated blue | [Settings](docs/github-light.png) |
| [`lobster`](src/foxglaze/themes/lobster/palette.css) | Deep navy and coral red | [Settings](docs/lobster.png) |
| [`nord`](src/foxglaze/themes/nord/palette.css) | Polar blue-gray and frost blue | [Settings](docs/nord.png) |
| [`notion`](src/foxglaze/themes/notion/palette.css) | Charcoal and muted blue | [Settings](docs/notion.png) |
| [`notion-light`](src/foxglaze/themes/notion-light/palette.css) | White, warm gray, and muted blue | [Settings](docs/notion-light.png) |

The Codex-inspired themes are unofficial Firefox adaptations. Ayu, Dracula, Lobster, and Nord are dark-only in the referenced catalog.

## Install or switch themes

Use [uv](https://docs.astral.sh/uv/getting-started/installation/) on Linux or Windows. The project uses Python 3.13 by default; uv can download it on the first run. Foxglaze has no runtime dependencies, and installing a bundled theme needs neither admin rights nor network access once Foxglaze is set up.

Clone the repository and enter the project folder (or download and extract the ZIP):

```bash
git clone https://github.com/V9EQ/foxglaze.git
cd foxglaze
```

**Quit Firefox completely** before installing, switching, or removing a theme. Use the same commands on Linux and Windows:

| Action | Command |
| --- | --- |
| Choose a theme interactively | `uv run foxglaze` |
| List themes | `uv run foxglaze themes` |
| Install or switch to Absolutely | `uv run foxglaze install absolutely` |
| List Firefox profiles | `uv run foxglaze list` |
| Uninstall the managed theme | `uv run foxglaze uninstall` |

If you'd rather run `foxglaze` from anywhere without cloning, install the command with `uv tool install git+https://github.com/V9EQ/foxglaze.git` and omit `uv run` from the examples. If the command isn't on your PATH, run `uv tool update-shell` and reopen your terminal.

For non-interactive installs, supply the theme ID. Open Firefox again after installing, switching, or uninstalling. If Foxglaze finds multiple profiles or misses yours, find the exact path in `about:support` → **Profile Folder** / **Profile Directory**, quit Firefox, and pass it to both install and uninstall:

```bash
uv run foxglaze install absolutely-light --profile "/path/to/your/firefox/profile"
```

```powershell
uv run foxglaze install absolutely-light --profile "C:\path\to\your\firefox\profile"
```

The installer writes `chrome/fx-theme-chrome.css` and `chrome/fx-theme-content.css`, adds marked imports to `userChrome.css` and `userContent.css`, and sets the stylesheet preference via a marked block in `user.js`. It leaves unrelated rules and preferences alone and does not change your active Firefox add-on theme. Use Firefox's built-in **System theme** if another theme conflicts.

### Migrating from Firefox Theme Installer or Arc Dark for Firefox

If you used `install.py`, run `uv run foxglaze install <theme>` to replace the managed theme in place or `uv run foxglaze uninstall` to remove it. Foxglaze also replaces managed files and imports from the older Arc Dark installer. If you copied the old CSS into your profile **by hand**, remove only that copy or its imports before using Foxglaze. It will not overwrite a manual copy it recognizes.

### Export for manual installation

Run `uv run foxglaze export absolutely --output ./exported-theme`. The output contains two standalone CSS files. Export refuses to overwrite existing files.

1. Set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true` in `about:config`.
2. Open your profile directory via `about:support`, then quit Firefox completely.
3. Copy the exported files into the profile's `chrome` folder (create it if needed). Copy only `userChrome.css` for toolbars and tabs, or only `userContent.css` for built-in pages.
4. If you already have a file with either name, do not overwrite it. Save the exported file under a different name and insert an `@import url("that-file.css");` at the top of your existing stylesheet, after `@charset` if present.
5. Restart Firefox.

### Remove

Use `uninstall` for a managed installation. It removes the managed styles and imports without deleting your own CSS. Firefox may retain the preference from `user.js`: reset it in `about:config` only if you don't use other custom styles. For a manual installation, remove only the exported files and any imports you added.

## Compatibility and troubleshooting

- The themes were checked on Firefox 161.0.1 and 162.0 on Linux with the standard Firefox theme active. CI runs installer tests on Linux and Windows; the browser UI has not been visually checked on Windows.
- Firefox does not officially support [`userChrome.css` or `userContent.css`](https://support.mozilla.org/en-US/kb/firefox-advanced-customization-and-configuration). Some browser elements can change between releases. OS-drawn menus and window borders, built-in artwork, and chosen wallpapers may keep their original appearance. Forced-colors and high-contrast settings take precedence.
- The profile picker opened from a running Firefox window uses the current profile's theme. The picker shown at startup keeps Firefox's default colors because no profile stylesheet has been loaded yet.
- Nothing changed? Check the actual profile and stylesheet preference and make sure Firefox completely exited. On Windows Store builds, `about:profiles` → **Root Directory** can help locate the profile.
- When reporting an issue, include the Firefox version, OS, theme ID, and affected page or UI element. Crop any private information from screenshots. Never share your profile folder.

## Add a palette

Copy [`src/foxglaze/themes/arc-dark/palette.css`](src/foxglaze/themes/arc-dark/palette.css) to `src/foxglaze/themes/<your-theme-id>/palette.css`. Keep the `:root` rule and its custom property names; use six-digit hex values for colors. Theme IDs use lowercase letters, digits, and hyphens. Foxglaze picks up the folder automatically and embeds its palette in the shared UI and page styles in [`src/foxglaze/shared/`](src/foxglaze/shared/).

Run `uv run --locked python -m unittest discover -s tests -v` to test, or `uv build` to build the source distribution and wheel. When changing the shared CSS, check the tabs, address bar, app menu, settings, and an unthemed web page. Also spot-check Print (`Ctrl+P`), Library (`Ctrl+Shift+O`), Clear History (`Ctrl+Shift+Del`, then cancel), Firefox View (`about:firefoxview`), and the Picture-in-Picture settings overlay with a light and a dark palette. For PDF changes, open `about:pdf#features` directly in a new tab, reload it, and open a PDF; the viewer controls may change, but the document itself should not. Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## Credits and license

The original stylesheets and installer are [MIT-licensed](LICENSE). Arc Dark is inspired by [Arc](https://github.com/jnsh/arc-theme) and [Afnan Khan's Arc Dark Theme](https://addons.mozilla.org/en-US/firefox/addon/arc-dark-theme-we/) ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)). The Codex-inspired palettes use color references from [DexThemes](https://www.dexthemes.com/), linked in each palette file. No upstream theme packages, code, or assets are bundled or relicensed. This independent project is not affiliated with Mozilla, OpenAI, GitHub, or Notion.
