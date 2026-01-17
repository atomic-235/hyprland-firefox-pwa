# Hyprland Firefox PWA

A wrapper script to launch Firefox URLs as PWA-like windows in Hyprland with tiled fullscreen mode.

## Problem

When using Firefox with Hyprland, there's no native way to:
- Launch a URL in a dedicated window that behaves like a PWA
- Automatically apply tiled fullscreen (maximized without hiding the bar)

Window rules based on title don't work because Firefox windows initially open with "Mozilla Firefox" as the title before changing to the page title.

## Solution

This script:
1. Launches Firefox with a specified profile and URL in a new window
2. Detects when the new window appears
3. Applies `fullscreenstate 0 2` (tiled fullscreen) to the new window

## Installation

```bash
# Copy the script to your local bin
cp firefox-pwa ~/.local/bin/
chmod +x ~/.local/bin/firefox-pwa
```

## Usage

```bash
firefox-pwa <profile> <url>
```

### Examples

```bash
firefox-pwa Personal https://web.whatsapp.com/
firefox-pwa Work https://outlook.office.com/mail/
```

## Desktop File Example

Create a `.desktop` file in `~/.local/share/applications/`:

```ini
[Desktop Entry]
Version=1.0
Name=WhatsApp
Comment=WhatsApp
Exec=/home/user/.local/bin/firefox-pwa Personal https://web.whatsapp.com/
Terminal=false
Type=Application
Icon=/path/to/whatsapp-icon.png
StartupNotify=true
```

## Requirements

- Hyprland
- Firefox
- jq

## How It Works

1. Captures all existing Firefox window addresses using `hyprctl clients`
2. Launches Firefox with the specified profile and URL
3. Polls for a new Firefox window (by comparing addresses)
4. Once detected, focuses the new window and applies tiled fullscreen

## License

MIT
