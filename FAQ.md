- [How do I install Waybar?](#how-do-i-install-waybar)
- [What modules are available?](#what-modules-are-available)
- [How do I add multiple instances of an module?](#how-do-i-add-multiple-instances-of-an-module)
- [The Workspace-Buttons have a strange hover effect](#the-workspace-buttons-have-a-strange-hover-effect)

***

## How do I install Waybar?

Have a look here: [Installation](https://github.com/Robinhuett/Waybar/wiki/Installation)

## What modules are available?

Have a look here: [Modules](https://github.com/Robinhuett/Waybar/wiki/Modules)

## How do I add multiple instances of an module?

Have a look here: [Multiple instances of a module](https://github.com/Robinhuett/Waybar/wiki/Configuration#multiple-instances-of-a-module)

## The Workspace-Buttons have a strange hover effect

This is an bug, wich is tracked in [#60](https://github.com/Alexays/Waybar/issues/60).

This can also be fix by adding the following snippet to your `style.css`:
```css
#workspaces button:hover {
  box-shadow: inherit;
  text-shadow: inherit;
}
```
