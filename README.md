# Notidian

Notidian adds folder pages, manual file ordering, nested page links, and text search to Obsidian on desktop. Notidian 0.1.3 is a free beta and requires no account or activation.

## Use Notidian

- A folder becomes a page when it contains a Markdown file with the same name. Select the folder name to open the page. Select the arrow to expand the folder.
- Use **Notidian: New page** to create a page. Use **New page** in a folder's menu to create a child page and add a link to the parent note.
- Drag rows to set a manual order. Use the center of a folder row to move an item into that folder. The order lives in `explorer-order.md` by default. Change its location from the Notidian settings.
- Use **Notidian: Sort Explorer** for the standard sort modes and the Search button to find notes by title or content.

## Installation and vault settings

Notidian requires Obsidian 1.15.1 or later on desktop. For manual installation, place `manifest.json`, `main.js`, and `styles.css` in a `notidian` folder inside `.obsidian/plugins/`, then enable Notidian in the vault.

On a fresh installation, enabling Notidian applies its defaults to the current vault. These include the editor and ribbon appearance, automatic link updates, deletion without Obsidian's confirmation prompt, core plugin settings, graph settings, and default hotkeys where none are already set.

When switching from an earlier development build, Notidian copies its settings and disables the earlier build to avoid overlapping behavior. The order note and your Markdown files stay in the vault.

## Privacy and source code

Notidian runs locally and accesses only the current vault. It uses no remote service or telemetry. The source code is maintained in a private repository. This repository contains the manifest and the files Obsidian uses to install the plugin.

Use of the free 0.1.2 and 0.1.3 releases is covered by the [Notidian license](LICENSE).
