---
layout: page
title: ScreenVisor
---

ScreenVisor is a Blender add-on for people who make tutorials and shorts. It shows on screen the keys you press, the mouse, and every command Blender runs, with the menu it lives in and its shortcut, so whoever watches can follow and repeat.

<figure class="video"><video src="{{ '/media/screenvisor-short.mp4' | relative_url }}" poster="{{ '/media/short-poster.jpg' | relative_url }}" controls muted loop playsinline preload="none"></video><figcaption>A 30-second short made by ScreenVisor itself: a scripted Blender session, the 9:16 visor closed on the view, the Glass look. Every key, every command and its menu path are on screen; nothing was added in editing except the captions.</figcaption></figure>

<figure class="video"><video src="{{ '/media/screenvisor-unique.mp4' | relative_url }}" poster="{{ '/media/unique-poster.jpg' | relative_url }}" controls muted loop playsinline preload="none"></video><figcaption>What key-display add-ons usually don't show: the keys typed inside a command, the menu path and the shortcut, a cancelled command, the path of a command run from search, a modifier change with its values, and the Glass look bending the view.</figcaption></figure>

## What you see on screen

- **Every key, also inside a command.** When you scale, type Z and 3, the card reads *Scale · Z · 3* while the scale runs, then the value it used. Esc shows the command as cancelled. Numbers typed in a row read as one value: `1.5`.
- **Where the command lives.** Each command gets a card with its menu path (*Object ▸ Apply ▸ Scale*) and its shortcut, including the hotkey of the menu it came from (*Ctrl A ▸ Scale*), in the language of Blender's interface.
- **The mouse,** drawn with the pressed button lit and the wheel moving. Nine styles. A 3Dconnexion SpaceMouse and a graphics-tablet pen appear by themselves when you use them.
- **Modifier changes** become cards too: *Bevel · Width 10 cm → 25 cm*.
- **A short visor:** a vertical frame (9:16, 4:5, 1:1 or 16:9) closes on the view and everything moves inside it.
- **Record mode:** while you record the screen, ScreenVisor keeps a log. When you stop, it writes subtitles, YouTube chapters and a list of the shortcuts used.

<div class="row-shots">
<figure class="shot"><img src="img/overlay-scale.png" alt="Scale card with Z and 3 typed during the command" width="300" loading="lazy"><figcaption>S, Z, 3, Enter: the keys typed inside the command are on the card.</figcaption></figure>
<figure class="shot"><img src="img/overlay-apply.png" alt="Apply Scale card with its menu path" width="300" loading="lazy"><figcaption>Picked from the Ctrl A menu: the path, and the menu's hotkey.</figcaption></figure>
<figure class="shot"><img src="img/overlay-cancel.png" alt="Rotate card cancelled" width="300" loading="lazy"><figcaption>R, Y, 45, Esc: the card shows the command was cancelled.</figcaption></figure>
</div>

## Install

You need Blender 4.2 or newer.

1. Download `screenvisor-x.y.z.zip`.
2. Drag the zip into the Blender window, or open *Edit › Preferences › Get Extensions › ⌄ › Install from Disk*.
3. The panel is in the 3D Viewport sidebar (**N**) on the **ScreenVisor** tab.

To update, disable the old version, drag in the new zip and enable it. No restart is needed.

## First steps

1. Open the sidebar (**N**), tab **ScreenVisor**, and press **Start** (or **Shift Alt K** anywhere).
2. Work as usual. Keys, the mouse and every command appear in the bottom-left corner of the largest 3D View.
3. Open **1 Style** and pick a look; click a picture to change the colors, the layout or the mouse.
4. For a vertical short, open **3 Short Visor** and press **Close the Visor**.
5. When you record: start your screen recorder, then press **Record** in step **4**. **Stop and Write Files** gives you subtitles and chapters.

<figure class="shot"><img src="img/panel-start.png" alt="ScreenVisor panel before starting" width="320" loading="lazy"><figcaption>Before Start: one button and four steps.</figcaption></figure>

## Where to read next

- [The panel](panel.html): every step and setting, in the order of the panel.
- [Looks, mice and layouts](looks.html): all presets, colors, layouts and mouse styles, and how to save your own.
- [Tutorials and shorts](shorts.html): recording, the visor, the subtitle and chapter files, editing.
- [Limits and help](limits.html): what it does not do, common questions, and how to report a problem.

## Licence

ScreenVisor is one complete product: no key, no account, no online check, nothing sent anywhere. The code is GPL-3.0-or-later; the bundled fonts (Archivo Narrow, IBM Plex Sans and Mono) are under the SIL Open Font License.
