---
layout: page
title: The panel
---

The panel is in the 3D Viewport sidebar (**N**) on the **ScreenVisor** tab. It has a header, one card with the main action, and four steps that open one at a time. The **?** button opens this guide at the step that is open.

## The header and the card

- **Expert** shows every setting of every step, in the same places, under the simple ones. Nothing moves.
- **?** opens this guide at the step you are in.
- The **gear** holds the rare settings: see [Settings](#settings).

The card says what ScreenVisor is doing (*Showing keys and actions*, *Visor closed on the short frame*, *Recording 01:24*) and has one button: **Start** or **Stop**. While ScreenVisor is stopped, nothing is drawn and nothing is listened to.

A closed step shows on its right what is set inside it: the preset, what is shown, the visor's state, the number of files written.

## Style

What everything looks like. A **preset** sets all of it at once; colors, layout and mouse can then be changed on top of it, and every setting can be tuned in Expert and saved as your own preset.

<div class="row-shots">
<figure class="shot"><img src="img/panel-style-look.png" alt="Style step: Look" width="300" loading="lazy"><figcaption>Look: the current preset as a picture.</figcaption></figure>
<figure class="shot"><img src="img/panel-style-pick.png" alt="Style step: colors, layout, mouse, position, size" width="300" loading="lazy"><figcaption>Colors, Layout, Mouse; Position; Size and Type.</figcaption></figure>
</div>

### Look

The picture shows the current preset: an action card, two key rows and the mouse. **Click the picture** to see every preset in a gallery. Under it, the preset list, **Revert** (appears when you changed something), **+** to save the current look as your own preset and **−** to delete one of yours.

### Colors, Layout, Mouse

The three pictures show the current colors, layout and mouse. **Click a picture** to open its gallery. The gallery opens next to the sidebar and stays open while you look: click a picture in it to use it, click anywhere outside it or press **Esc** to close it without a change. The current choice has a frame.

While ScreenVisor is stopped, a click on a picture opens Blender's own picture menu instead: pick one in it the same way (it closes when the mouse leaves it).

<div class="row-shots">
<figure class="shot"><img src="img/gallery-mouse.png" alt="Mouse gallery" width="420" loading="lazy"><figcaption>The mouse gallery. Every variant is shown in [Looks, mice and layouts](looks.html).</figcaption></figure>
<figure class="shot"><img src="img/gallery-layout.png" alt="Layout gallery" width="420" loading="lazy"><figcaption>The layout gallery: where keys, mouse and card sit.</figcaption></figure>
</div>

Colors replace only colors; Layout replaces only the corner, the flow and the offsets; Mouse replaces only the mouse. Sizes, fonts and shapes stay.

### Position

- **Corner** — where the keys, the mouse and the card sit: bottom or top, left, centre or right.
- **Offset X**, **Offset Y** — their distance from the side and from the bottom (or top) of the editor, or of the short's frame when the visor is closed. In pixels of a 1080p screen; ScreenVisor scales them to your screen.

The drawn mouse has a fixed place: it does not move when the keys next to it get wider or narrower, and its place is kept while it is hidden, so the keys do not jump.

### Size and Type

- **Everything** — the size of all of it.
- **Text** — the key and card text, in pixels of a 1080p screen.
- **Cards** — the action cards, relative to the text.
- **Mouse** — the drawn mouse, relative to a key row (2 by default).
- **Font** — Blender's interface font, Archivo Narrow (narrow, good for shorts), IBM Plex Sans or Mono (bundled), or your own file.

Nothing ever leaves the editor or the short's frame: if keys or a card would not fit, they get smaller first, and text is cut only when even that is not enough.

### Expert settings

With **Expert** on, the rest of the look is in six groups that open one at a time: Text, Spacing, Shape, Colors, Layout, Animation, plus **Save and Share** (export the look as a `.json` file, import one). **Colors from Blender Theme** (in Colors) takes the key, card and accent colors from your current Blender theme.

<figure class="shot"><img src="img/panel-style-expert.png" alt="Expert groups of the Style step" width="300" loading="lazy"><figcaption>Expert: the Spacing group open.</figcaption></figure>

All settings of a look, with their default values (the defaults of a new look; each preset sets many of them):

{% include style-table.md %}

## Show

What appears on screen.

<figure class="shot"><img src="img/panel-show.png" alt="Show step with Details open" width="300" loading="lazy"><figcaption>Show, with Expert's Details open.</figcaption></figure>

**On Screen** — **Keys**, **Mouse** and **Actions** (the cards). **Mouse Always On** keeps the drawn mouse on screen; otherwise it fades a few seconds after you last used the mouse.

**On the Action Card** — **Menu Path**, **Values** (what you typed and what the command used), **Shortcut**, **Modifier Changes** (a card when a modifier or constraint setting changes).

**Attention** — **Ripples** (a ring where you click), **Line** (from the card to the button you clicked, when the command came from a button), **Spotlight** (darkens every editor except the one under the mouse; **Spotlight Strength**).

**Details** (Expert)

- **Show In** — *Main 3D View* (the largest 3D Viewport) or *Editor Under Mouse* (follows the editor you work in).
- **Modifier Keys Alone** — show Ctrl, Shift, Alt while held, before the key.
- **Wheel** — show wheel steps as entries (*Wheel ↓ ×5*).
- **Clicks in the List** — mouse buttons as entries next to the keys (the drawn mouse is separate).
- **Selection Clicks** — cards for plain click-selection (off: they would fill the screen).
- **Typed Text** — what is typed in the Text Editor and the Console. Off by default: those show as *Typing*. Text typed into fields of the interface is never shown.
- **Repeat Window** — the same keys again within this time count up (×2, ×3).

## Short Visor

A vertical frame for shorts. **Close the Visor** darkens everything outside a 9:16 frame in the 3D View, and the keys, the mouse, the cards and the chapter titles move inside it, sized for a phone. It is display only: record the whole screen and crop to the frame when you edit (see [Tutorials and shorts](shorts.html)).

<figure class="shot"><img src="img/panel-visor.png" alt="Short Visor step" width="300" loading="lazy"><figcaption>The visor is closed; the sidebar stays readable.</figcaption></figure>

- **9:16 / 4:5 / 1:1 / 16:9** — the frame's proportions.
- **Height** — the frame's height, as a share of the 3D View.
- **Move Frame** — move the frame with the mouse; click to place it, right-click or Esc to cancel. The button next to it centres it.
- **Follow Mouse** — the frame glides after the cursor (with a calm zone in the middle). In Expert: **X**, **Y** and the follow speed.
- **Size in Visor** (Style ▸ Expert ▸ Layout) — how much larger things are inside the frame.

<figure class="wide"><img src="img/overlay-visor.png" alt="The visor closed on a 9:16 frame in Edit Mode" width="420" loading="lazy"><figcaption>The visor closed, in Edit Mode, during a bevel: the card and the keys are inside the frame.</figcaption></figure>

## Record

A log of what you do while you record the screen, and the files it becomes.

<figure class="shot"><img src="img/panel-record.png" alt="Record step after a recording" width="300" loading="lazy"><figcaption>After a recording: the files written.</figcaption></figure>

1. Start your screen recorder.
2. Press **Record**. A 3-2-1 countdown appears in the 3D View: it is your sync point when you edit, and the log starts at its end.
3. Work. **Chapter Title** (or **Shift Alt H**) shows a large title on screen and becomes a YouTube chapter.
4. Press **Stop and Write Files**.

ScreenVisor writes, next to the `.blend` file (in a folder `<file>_screenvisor`), or in *Documents/ScreenVisor* when the file is not saved yet:

| File | What it holds |
|---|---|
| `…_actions.srt` | Subtitles: every command, with its shortcut and values or its menu path |
| `…_keys.srt` | Subtitles: every key (optional, **Keys Subtitles**) |
| `…_chapters.txt` | YouTube chapters, ready to paste in the description |
| `…_shortcuts.md`, `…_shortcuts.csv` | Every command used, with shortcut, menu path, how many times, first use |

**Open Folder** opens it. In Expert: **Countdown** on or off, **Keys Subtitles**, **Video Starts Earlier By** (if your recorder started before the countdown ended, the subtitles are shifted by that much) and the **Folder**.

YouTube shows chapters only from three titles up, each at least 10 s long; the panel tells you when this is not the case.

<figure class="shot"><img src="img/overlay-chapter.png" alt="A chapter title on screen" width="420" loading="lazy"><figcaption>A chapter title.</figcaption></figure>

## Settings

The gear in the header:

- **Keep Autosave Working** — Blender pauses its own autosave while any add-on listens to the keyboard, and ScreenVisor does. With this on, ScreenVisor saves the autosave file itself, following Blender's settings (on/off, interval). On Blender 5.2 and newer it is Blender's own autosave; before that, a copy saved when you pause.
- **Start with Blender** — start showing keys when Blender opens.
- Messages, if something went wrong while drawing.

## Hotkeys

They work anywhere in Blender and can be changed in *Preferences › Keymap* (search *ScreenVisor*). ScreenVisor does not show its own hotkeys on screen.

{% include hotkeys.md %}
