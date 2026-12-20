# Changelog

## 1.2.1
- Windows: uninstalling finishes even when it has its own copy of Node (Windows won't delete a program while it runs, so the last of it goes a moment after).

## 1.2.0
- **roomy works on Windows.** It finds temporary files Windows and apps left behind, browser and app caches
  (Chrome, Edge, Firefox, Discord, Spotify, VS Code…), npm, pip and NuGet downloads, old installers (.exe, .msi)
  and node_modules in old projects, and can empty the Recycle Bin. On Windows, things go to roomy's own trash
  first (in your .roomy folder), so **u** still puts them back. Sizes are added up by roomy itself.
- How full the disk is comes straight from the system now (quicker, and the same everywhere).

## 1.1.0
- **Light or dark, set once for every app:** press **L** in pca (or `pca look light`, `pca look dark`, `pca look auto`). When it's light, roomy uses Shore; when it's dark, Pool.

## 1.0.0
- roomy is born. See how full your disk is, tick the easy wins (old installers, app caches, Xcode
  leftovers, package downloads, node_modules in old projects, the Trash) and press Enter.
- Everything goes to the Trash first and **u** (or `roomy putback`) puts it back. Emptying the Trash
  is never ticked for you and always asks first.
- **Biggest folders**: look inside the folders that take the most space, show them in Finder, or move
  one to the Trash.
- `roomy check` lists what could be cleared without changing anything.
