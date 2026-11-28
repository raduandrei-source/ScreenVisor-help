---
layout: page
title: Limits and help
---

## What ScreenVisor is not

- **It does not record or edit video.** Use your screen recorder and your video editor; ScreenVisor draws on the screen and writes subtitle, chapter and shortcut files.
- **It does not crop.** The short visor only composes the shot; crop to the frame in your editor.
- **It sends nothing anywhere.** No account, no key, no network. The guide opens in your browser.

## What it does not show

- **Keys pressed inside a menu or a popup.** Blender gives menus the keys first, so ScreenVisor sees the key that opened the menu and the command that the menu ran (with its path), not the letters typed to search in it.
- **Text typed into fields** (names, numbers in the panels, searches): never, on purpose.
- **The top bar and the status bar** cannot be drawn on by add-ons, so the visor and the spotlight do not darken them.
- **Commands run from Python scripts** do not reach Blender's history of commands, so they get no card. Commands run from menus, buttons, shortcuts and the search do.
- **Live values in Edit Mode.** In Object Mode the card shows the value while you move, scale or rotate (*X 2 m*, *×3*, *Y 45°*). In Edit Mode it shows what you type and, after Enter, the value the command used.
- **Property cards** are made for modifiers and constraints of the active object. Other properties changed in the panels (materials, render settings) do not get a card.
- **SpaceMouse values:** Blender does not pass them to add-ons; ScreenVisor shows what the 3D mouse did to the view (orbit, pan, zoom) and its keys.

## Common questions

**Autosave stopped while ScreenVisor runs.** Blender pauses its own autosave whenever an add-on listens to the keyboard. Keep **Keep Autosave Working** on (the gear): ScreenVisor then writes the autosave file itself, at Blender's interval. Recover it as usual with *File › Recover › Auto Save*.

**Nothing appears.** Press **Start** (or **Shift Alt K**). The keys are drawn in the largest 3D View, or in the editor under the mouse if **Show In** is set so. With the visor closed, they are inside the frame.

**A button of the drawn mouse looked stuck.** That happened when a menu took the release of the button. ScreenVisor now lets go after 0.7 s without news, or at the next click.

**Another add-on shows keys too.** Two listeners work, but they draw over each other. Turn one off while recording.

**The text is too small on a phone.** Close the visor and raise **Size in Visor** (Style ▸ Expert ▸ Layout), or use **Everything** in Size and Type. The Short layout and Archivo Narrow help too.

**Where are my presets?** In the add-on's user folder (*Preferences › Add-ons › ScreenVisor*, the folder of the extension), one `.json` file each. **Save and Share** exports and imports them.

## Report a problem

Write to **gmcis.cutvisor@gmail.com** with the Blender version, the ScreenVisor version (*Preferences › Add-ons › ScreenVisor*) and what you did. A screenshot of the panel and of the **Messages** under the gear helps.

## Version history

**1.0.1** — **Mouse Line**, a new color: the lines of the Hairline, Cap, Dots and Pen mice, dark on a light scene. After choosing from a gallery opened by a panel picture, the next key now reaches Blender (Blender's own picture menu, still open under the gallery, took it). A click on a panel button or slider no longer shows as *LMB drag*, and the mouse button no longer stays lit after it.

**1.0.0** — first release: keys and mouse, keys inside commands, action cards with menu path, shortcut and values, cancel detection, modifier cards, nine mouse styles with SpaceMouse and pen, presets, colors, layouts and galleries opened by clicking their pictures, the Glass lens, the short visor, spotlight, chapter titles, Record mode with subtitles, chapters and a shortcut list, kept autosave. Blender 4.2 LTS to 5.3.
