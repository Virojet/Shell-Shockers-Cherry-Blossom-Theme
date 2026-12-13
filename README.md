<div align="center">

<img src="./icon.svg" width="96" alt="">

# Shell Shockers — Cherry Blossom Theme

**A pink cherry blossom look for [Shell Shockers](https://shellshock.io), with petals drifting over the menus.**

<br>

[![Install Cherry Blossom Theme](https://img.shields.io/badge/Install_Cherry_Blossom-one_click-e57aa8?style=for-the-badge&logo=tampermonkey&logoColor=white)](https://raw.githubusercontent.com/Virojet/Shell-Shockers-Cherry-Blossom-Theme/main/Shell-Shockers-Cherry-Blossom.user.js)

[![Version](https://img.shields.io/badge/version-2.1.6-a24d80?style=flat-square)](./Shell-Shockers-Cherry-Blossom.user.js)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](./LICENSE)
[![Installs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fabacus.jasoncameron.dev%2Fget%2Fvirojet-cherry-blossom%2Finstalls&query=%24.value&label=installs&color=2ea44f&style=flat-square)](#privacy)

</div>

---

## Install

1. **Get Tampermonkey** for your browser: [Chrome](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) · [Edge](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd) · [Firefox](https://addons.mozilla.org/firefox/addon/tampermonkey/) · [Opera GX & others](https://www.tampermonkey.net/) (or use [Violentmonkey](https://violentmonkey.github.io/))
2. **[Click here to install the Cherry Blossom Theme](https://raw.githubusercontent.com/Virojet/Shell-Shockers-Cherry-Blossom-Theme/main/Shell-Shockers-Cherry-Blossom.user.js)**, then press **Install** on the page that opens
3. **Reload [shellshock.io](https://shellshock.io)**

> [!TIP]
> **Theme not showing?** Chrome, Edge, Brave and Opera need one extra switch: open your browser's **Extensions** page → **Tampermonkey** → **Details** → turn on **Allow User Scripts**. Then reload the game. [Step by step for each browser](https://github.com/Virojet/Shell-Shockers-Better-Hud-Mod#allow-user-scripts)

## What's new in 2.1.6

- **Game 1.2 polish:** themed the parts the game colours on its own (the striped rows on your Profile stats, the in-match score panel and a few popups), and fixed the Game Mode and Servers buttons, whose text was nearly invisible.

## What's new in 2.1.5

- Restyled the game 1.2 **Friends List**: plum rows in two shades with a dark header, a pink selected tab, and a matching friend-code panel. The join, invite and remove icons in each row no longer get boxed in by the theme's button style, and invite toasts lose the game's leftover teal.

## What's new in 2.1.4

- Added `data-version` (`2.1.4`) to the `#ss-sakura-style` stylesheet element so Better HUD's **Other Mods** page displays the installed theme version and checks for updates.

## What's new in 2.1.3

- **Better HUD, Crosshair Mod & Mod Menu compatibility:** scoped button overrides away from mod panels and controls, and added `--ssb-*` palette tokens so Better HUD, Crosshair Mod, and Stats Mod match Cherry Blossom colors.
- **Reduce Motion:** falling petals automatically hide when `@media (prefers-reduced-motion: reduce)` is enabled.

## What's new in 2.1.2

- **Better HUD & Crosshair Mod compatibility:** scoped the pink crosshair CSS without wildcard selectors or `!important`, so custom crosshairs retain priority.
- **All 77 Shell Shockers mirror domains** are now covered in `@match`.

## What it changes

- **Menus, panels, tabs, popups and text fields** turn pink and plum, on a dark plum background.
- **Buttons** get a soft plum finish that lightens when you hover them.
- **The loading screen** fades from plum to blossom pink, with a pink progress bar and a "✿ Cherry Blossom ✿" title.
- **Petals fall** gently across the screen. They hide while you're aiming in a match, so they never get in your way.
- **Team colors stay the same**, so you can still tell teams apart.

It's cosmetic only: it adds a stylesheet and the falling petals, and has no account code. The only request it makes is the anonymous install count described under [Privacy](#privacy). It **updates by itself** through Tampermonkey. To turn it off, switch it off in Tampermonkey and reload the game.

## Privacy

- **Install count:** the first time it runs, one anonymous hit goes to a public counter ([Abacus](https://abacus.jasoncameron.dev)) so the installs badge above stays current. No settings, names or IDs. It's sent once per browser; the `ssCherryBlossom-install-counted` key in site storage remembers it.

## License

[MIT](./LICENSE)
