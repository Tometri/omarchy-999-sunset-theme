# 999 Sunset

Install (in Omalauncher's Linux terminal — not Termux):

```
git clone https://github.com/Tometri/omarchy-999-sunset-theme.git ~/.config/omarchy/themes/999-sunset
```

Then pick "999 Sunset" in the style screen (long-press home). The `omarchy theme install` / `omarchy-theme-set` commands don't exist in Omalauncher's Linux — the clone above is the install.

An Omarchy theme for Omalauncher, built from Tree's music.

**The idea:** the dark core of his SoundCloud — Juice WRLD (~700 likes, 17%
of everything, mostly unreleased/leak uploads) and the City Morgue family
(ZillaKami 121, SosMula 82, ~218 together) — on a near-black violet base,
lit by the sunset accents of his other lanes: city pop and synthwave
(Anri, Miki Matsubara, Akina Nakamori, Nujabes), future funk, and the
classic-rock warmth of GeezeMode, his newest playlist (Sep 18, 2026).

**Palette**

| Role | Hex | From |
| --- | --- | --- |
| background | `#0d0b12` | late-night leak listening, near-black violet |
| foreground | `#e6e1f2` | lavender-white text |
| accent | `#ff2e63` | neon pink-red — the 999 energy |
| red | `#ff3b5c` | City Morgue / Juice WRLD red |
| yellow | `#ffb454` | sunset gold — city pop, GeezeMode |
| cyan | `#22d3ee` | neon teal — future funk, synthwave |
| magenta | `#e879f9` | emo-rap haze purple |
| green | `#57d977` | terminal green, kept muted so the dark stays dark |

**Files**

- `colors.toml` — the 22-key palette; drives the launcher, terminal,
  bar, notifications, and Linux apps when the theme is applied.
- `backgrounds/0-999-sunset.webp` — 1008x2240 wallpaper: a lone figure
  with headphones on a rooftop above a neon pink/violet city. Dark
  lower third keeps home-screen text readable.
- `icons.theme` — `Yaru-magenta`, the closest Yaru icon set to the
  pink/purple accent. Linux file-manager icons only; Android app icons
  are not recolored by themes (unverified whether Omalauncher recolors
  any launcher icons — assume it doesn't).

**Apply:** pick "999 Sunset" in the style screen (long-press home) after cloning. There is no `omarchy-theme-set` command in Omalauncher's Linux.
