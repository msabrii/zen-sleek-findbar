# Sleek Find Bar

An Arc-inspired find bar for [Zen Browser](https://zen-browser.app). Press <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>F</kbd> and instead of a full-width strip you get a compact floating pill in the top-right corner of the page.

![Sleek Find Bar in light and dark mode](screenshots/hero.png)

## What it does

- Floats the find bar as a 340px rounded pill in the top-right, with a soft shadow and background blur
- Tints the pill with your current workspace's accent colour (`--zen-primary-color`), in both light and dark mode
- Arc-style layout: search icon → text → match count → up/down arrows → divider → close
- Hides the extra toggles (Highlight All, Match Case, Diacritics, Whole Words) for a clean look
- Turns the text red when there are no matches
- Small fade-and-slide animation when it opens

![Close-up of the find bar in light and dark mode](screenshots/closeup.png)

## Install

### With Sine
Open Sine's marketplace, choose to add a mod from a repository and enter `msabrii/zen-sleek-findbar`.

### Manually
1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Open `about:support` → **Profile Folder** → **Open Folder**.
3. Create a `chrome` folder if it doesn't exist, and copy `userChrome.css` into it (or `@import` it from your existing `userChrome.css`).
4. Restart Zen.

## Compatibility

- Built for Zen Browser. Other Firefox forks will work but won't get the workspace tint (it falls back to grey).
- Don't use it together with [zen-better-findbar](https://github.com/RobotoSkunk/zen-better-findbar); both restyle the same elements.

## Credits

Selectors follow [RobotoSkunk/zen-better-findbar](https://github.com/RobotoSkunk/zen-better-findbar) (MIT). Visual design inspired by Arc's find bar; not affiliated with The Browser Company.

## License

MIT
