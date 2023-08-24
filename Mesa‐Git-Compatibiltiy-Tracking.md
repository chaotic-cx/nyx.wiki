## Know to work:

Most things work out-of-the box.

[Pedro](https://github.com/PedroHLC) daily tests: Sway, Gamescope, Firefox, Alacritty, nixpkgs' Steam (including Soldier and Proton), proprietary Google Chrome, mesa-demos (glxgears, eglgears), vulkan-tools (vkcube), Flatpak's Heroic Launcher, and much more from [his system](https://github.com/PedroHLC/system-setup).

## Currently not working:

- GDM (and it rips you from starting a Wayland-session and hardware-accelerated X11-session).
  - Reason: rips our "GBM_BACKENDS_PATH" method's envvars.
  - Solution: None so far, suggestions are welcomed.
  - Temporary bypass: Follow thes suggestion in [this comment](https://github.com/chaotic-cx/nyx/issues/260#issuecomment-1678919437).

## Reporting issues:

Use: [Issue #260](https://github.com/chaotic-cx/nyx/issues/260)