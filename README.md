# Pequod Nautical Themes for Zed

> *"Call me Ishmael..."* — Herman Melville, *Moby-Dick*

Three Moby-Dick-inspired themes for the Zed editor — abyssal sea blues, storm greys, weathered brass and rope, bone and ivory scrimshaw, faded parchment charts, lantern amber — and a white whale watching over your editor.

- **Pequod Night** — dark abyssal sea
- **Nantucket Parchment** — light sea-chart parchment
- **Ahab's Storm** — high-contrast storm dark

These are the Zed counterparts of the [JetBrains Pequod themes](https://github.com/WillCraig/pequod-theme) (see that repo for palette tables, contrast notes and the rendered preview). Every colour is generated from the same canonical palettes as the JetBrains themes, so the two ports cannot drift apart: every syntax colour is WCAG ≥ 7:1 against its editor background, tuned for real all-day coding.

## Screenshots

Real Zed 1.33 captures of all three variants, using the same small Rust project — project panel, tabs, git gutter, runnable indicator and terminal ANSI colours all on display.

**Pequod Night**

![Pequod Night in Zed](screenshots/pequod-night.png)

**Nantucket Parchment**

![Nantucket Parchment in Zed](screenshots/nantucket-parchment.png)

**Ahab's Storm**

![Ahab's Storm in Zed](screenshots/ahabs-storm.png)

## Install

**From the Zed extension store:** Extensions (`zed: extensions`) → search “Pequod” → Install, then pick a variant in the theme selector (`zed: themes`).

**As a dev extension (from the canonical repo):** clone [pequod-theme](https://github.com/WillCraig/pequod-theme), open Zed's extensions page, choose *Install Dev Extension*, and select the `zed/` directory — or just copy the theme file into your local themes folder:

```bash
cp zed/themes/pequod.json ~/.config/zed/themes/   # macOS/Linux
# Windows: %USERPROFILE%\AppData\Roaming\Zed\themes\
```

Then select **Pequod Night**, **Nantucket Parchment** or **Ahab's Storm** in the theme selector.

## Notes

- `themes/pequod.json` is **generated — do not edit it here.** Palettes live in the canonical repo (`tools/generate_themes.py`); run `python3 tools/generate_zed.py` there to regenerate. Please file issues and PRs there too.
- Two JetBrains details have no Zed equivalent: the whale editor watermark/frame artwork (Zed themes have no background images), and rainbow brackets (Zed has a single bracket colour). Everything else — UI surfaces, syntax, terminal ANSI, diagnostics, diff and search colours — maps from the shared palettes.
- This repository is a publishing mirror of the canonical repo's `zed/` directory, synced automatically on release. It exists because the Zed extension store requires each extension to live in its own repository.

## License

MIT — see [LICENSE](LICENSE). *Moby-Dick* is in the public domain; all artwork in the canonical repo is original.

*“There she blows! …”*
