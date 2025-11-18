# Zorin Fallout Green

A modern high-contrast dark GTK theme for Zorin 17 / GNOME with neon green accents inspired by Fallout 3.

## What's included

- `gtk-4.0/gtk.css` - Main GTK4 stylesheet (primary)
- `gtk-3.0/gtk.css` - Simple GTK3 fallback
- `index.theme` - Basic theme metadata

## Installation

### Option 1: User installation

1. Copy the folder into your local themes directory:

```bash
mkdir -p ~/.themes
cp -r zorin-fallout-green ~/.themes/
```

2. Select the theme using GNOME Tweaks or run:

```bash
gsettings set org.gnome.desktop.interface gtk-theme "zorin-fallout-green"
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

### Option 2: System-wide installation

```bash
sudo mkdir -p /usr/share/themes
sudo cp -r zorin-fallout-green /usr/share/themes/
gsettings set org.gnome.desktop.interface gtk-theme "zorin-fallout-green"
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

## Features

- **No transparency**: All backgrounds are solid dark greens or near-black for consistent dark appearance
- **Dark-mode support**: Explicit `prefers-color-scheme: dark` variables so apps reliably detect dark mode
- **High contrast**: Neon green (#39FF14) accents on dark surfaces for excellent readability
- **Accessibility**: Visible focus rings and high-contrast mode support
- **Modern design**: Rounded corners, subtle shadows, clean typography

## Color Palette

- Background: `#060906` (near-black)
- Surface: `#07120b` (very dark green)
- Panel: `#08140c` (dark green)
- Foreground: `#dfffe6` (light green-white)
- Accent: `#39FF14` (neon green)
- Accent Strong: `#22A900` (darker green)
- Border: `#0f2820` (dark green-grey)

## Notes

- Some modern libadwaita apps use built-in styling and may not fully adhere to GTK themes
- This stylesheet targets common widgets and libadwaita classes where possible
- For stronger neon effects or different contrast levels, edit the CSS variables in `gtk-4.0/gtk.css`

## Changes from v1

- Transparency removed: transparent backgrounds and translucent overlays were replaced with solid dark-green or near-black surfaces
- Dark-mode support: explicit dark-mode CSS variables added and `prefers-color-scheme: dark` covered so apps that query system color-scheme will receive dark values

## License

Public domain / permissive. Use and modify however you'd like.
