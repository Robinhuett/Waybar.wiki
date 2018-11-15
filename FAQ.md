- [How do I install Waybar?](#how-do-i-install-waybar)
- [What modules are available?](#what-modules-are-available)
- [How do I add multiple instances of a module?](#how-do-i-add-multiple-instances-of-a-module)
- [The Workspace-Buttons have a strange hover effect](#the-workspace-buttons-have-a-strange-hover-effect)
- [How can I generate a debug build?](#how-can-i-generate-a-debug-build)

***

## How do I install Waybar?

Have a look here: [Installation](https://github.com/Robinhuett/Waybar/wiki/Installation)

## What modules are available?

Have a look here: [Modules](https://github.com/Robinhuett/Waybar/wiki/Modules)

## How do I add multiple instances of a module?

Have a look here: [Multiple instances of a module](https://github.com/Robinhuett/Waybar/wiki/Configuration#multiple-instances-of-a-module)

## The Workspace-Buttons have a strange hover effect

This is a bug, wich is tracked in [#60](https://github.com/Alexays/Waybar/issues/60).

This can also be fix by adding the following snippet to your `style.css`:
```css
#workspaces button:hover {
  box-shadow: inherit;
  text-shadow: inherit;
}
```

## How can I generate a debug build?

A debug build can be helpfull when fixing bugs, because it generates a backtrace with debugging symbols.

This can be done with this command: `meson build --buildtype=debug`
