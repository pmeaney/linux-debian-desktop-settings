# Rectangle-Style Window Management for XFCE

This guide sets up macOS Rectangle-like window positioning using keyboard shortcuts on XFCE.

## Installation

Install required tools:

```bash
sudo apt install xdotool wmctrl
```

## Create the Window Position Script

Create the script directory and file:

```bash
mkdir -p ~/.local/bin
nano ~/.local/bin/window-position.sh
```

Paste this script:

```bash
#!/bin/bash
case "$1" in
  left-half)
    wmctrl -r :ACTIVE: -b remove,maximized_vert,maximized_horz
    wmctrl -r :ACTIVE: -e 0,0,0,$(xdotool getdisplaygeometry | awk '{print $1/2}'),$(xdotool getdisplaygeometry | awk '{print $2}')
    ;;
  right-half)
    wmctrl -r :ACTIVE: -b remove,maximized_vert,maximized_horz
    wmctrl -r :ACTIVE: -e 0,$(xdotool getdisplaygeometry | awk '{print $1/2}'),0,$(xdotool getdisplaygeometry | awk '{print $1/2}'),$(xdotool getdisplaygeometry | awk '{print $2}')
    ;;
  upper-left)
    wmctrl -r :ACTIVE: -b remove,maximized_vert,maximized_horz
    wmctrl -r :ACTIVE: -e 0,0,0,$(xdotool getdisplaygeometry | awk '{print $1/2}'),$(xdotool getdisplaygeometry | awk '{print $2/2}')
    ;;
  lower-left)
    wmctrl -r :ACTIVE: -b remove,maximized_vert,maximized_horz
    wmctrl -r :ACTIVE: -e 0,0,$(xdotool getdisplaygeometry | awk '{print $2/2}'),$(xdotool getdisplaygeometry | awk '{print $1/2}'),$(xdotool getdisplaygeometry | awk '{print $2/2}')
    ;;
  upper-right)
    wmctrl -r :ACTIVE: -b remove,maximized_vert,maximized_horz
    wmctrl -r :ACTIVE: -e 0,$(xdotool getdisplaygeometry | awk '{print $1/2}'),0,$(xdotool getdisplaygeometry | awk '{print $1/2}'),$(xdotool getdisplaygeometry | awk '{print $2/2}')
    ;;
  lower-right)
    wmctrl -r :ACTIVE: -b remove,maximized_vert,maximized_horz
    wmctrl -r :ACTIVE: -e 0,$(xdotool getdisplaygeometry | awk '{print $1/2}'),$(xdotool getdisplaygeometry | awk '{print $2/2}'),$(xdotool getdisplaygeometry | awk '{print $1/2}'),$(xdotool getdisplaygeometry | awk '{print $2/2}')
    ;;
  maximize)
    wmctrl -r :ACTIVE: -b add,maximized_vert,maximized_horz
    ;;
esac
```

Save with `Ctrl+O`, `Enter`, then `Ctrl+X`.

Make the script executable:

```bash
chmod +x ~/.local/bin/window-position.sh
```

## Configure Keyboard Shortcuts

1. Open **Settings** → **Keyboard** → **Application Shortcuts**
2. Click **Add** for each shortcut below
3. **Important:** Use the full path `/home/YOUR_USERNAME/.local/bin/window-position.sh` (replace YOUR_USERNAME)-- for example, on my robotics PC i use "debianone" as in, its the first one.  So, I use: "/home/debianone/" on that particular pc.  To check that, run `whoami` or even `echo $HOME` to get home directory path.  (in the keyboard shortcuts, `~` does not get expanded, hence you must use the whole, absolute file path to the .sh file.)

### Suggested Keyboard Shortcuts

| Command | Suggested Shortcut | Description |
|---------|-------------------|-------------|
| `/home/YOUR_USERNAME/.local/bin/window-position.sh left-half` | `Ctrl+Alt+Left` | Left half |
| `/home/YOUR_USERNAME/.local/bin/window-position.sh right-half` | `Ctrl+Alt+Right` | Right half |
| `/home/YOUR_USERNAME/.local/bin/window-position.sh upper-left` | `Ctrl+Alt+U` | Upper left quarter |
| `/home/YOUR_USERNAME/.local/bin/window-position.sh lower-left` | `Ctrl+Alt+J` | Lower left quarter |
| `/home/YOUR_USERNAME/.local/bin/window-position.sh upper-right` | `Ctrl+Alt+I` | Upper right quarter |
| `/home/YOUR_USERNAME/.local/bin/window-position.sh lower-right` | `Ctrl+Alt+K` | Lower right quarter |
| `/home/YOUR_USERNAME/.local/bin/window-position.sh maximize` | `Ctrl+Alt+Up` | Maximize |

Choose whatever key combinations work best for you!

## Testing

After adding shortcuts, test them by:
1. Opening any window
2. Pressing the keyboard shortcut
3. The window should snap to the configured position

## Troubleshooting

If shortcuts don't work:
- Verify the script exists: `ls -la ~/.local/bin/window-position.sh`
- Test manually: `~/.local/bin/window-position.sh left-half`
- Make sure you used the full path (not `~`) in keyboard shortcuts
