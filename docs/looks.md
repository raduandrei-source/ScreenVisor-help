---
layout: page
title: Looks, mice and layouts
---

Every look is built from four choices: a **preset** (the whole style), **colors** (a matched family laid over it), a **layout** (where things sit) and a **mouse**. Pick each one by clicking its picture in the panel's galleries; then tune anything in Expert and save it as your own preset.

## Presets

A preset sets fonts, sizes, shapes, colors, motion and the mouse at once.

{% include presets.html %}

The **Hairline**, **Glass**, **Paper** and **Quiet Text** presets are the quiet ones: soft contrast, thin or no borders, one capsule for a whole combination (*Ctrl Shift D*) with the modifiers in a softer tone. The others draw one key cap per key.

### Glass

**Glass** is a real lens: the keys and the cards bend what is behind them, like a glass capsule. The grid lines and the edges of your model curve at the rounded rim, the middle is magnified a little, and the rim catches the light. Two settings in Style ▸ Expert ▸ Shape set it for any look:

- **Glass Lens** — how much the plates bend the view (0 is off; Glass uses 0.75).
- **Frost** — how much the glass blurs what is behind it.

Keep the plate colors fairly transparent (the alpha of Key and Card in Colors) so the bent view shows through.

## Colors

A color family changes only colors: key plates and text, modifiers, the card, the accent, the mouse, the ripples, the visor frame and the chapter titles. Shapes and sizes stay. **Colors from Blender Theme** (Style ▸ Expert ▸ Colors) builds one from your current Blender theme.

**Mouse Line** (Style ▸ Expert ▸ Colors) is the color of the lines of the Hairline, Cap, Dots and Pen mice. A family or a preset sets it light, for the usual dark Blender scene; on a light scene (a white floor, a light theme) set it dark so the mouse stays visible. Choosing another family or preset sets it again.

{% include colors.html %}

## Layouts

A layout changes only where things sit: the corner, keys in a column or in one line, where the card goes and the offsets from the edges. Change the offsets afterwards in **Position**.

{% include layouts.html %}

**Ticker** and **Ticker Center** put the keys in one line, side by side; when the line would leave the editor, the oldest keys leave first. **Short** keeps everything high enough to clear the bottom bar of a phone app.

## Mice

The drawn mouse has a fixed place next to the keys and is 2 key rows tall by default (**Mouse** size in Size and Type). The pressed button is lit; the wheel grows when the middle button is down and shows an arrow when it scrolls. The pictures below show each mouse over the grey of the 3D View, where it is drawn.

{% include mice.html %}

A button stays lit as long as the command it started is running (an orbit with the middle button, a box selection with the left one), even when the mouse rests. A menu that opens on a click (the right-click menu) keeps the button's release for itself; ScreenVisor lets go of the button after 0.7 s without news, or at the next click, so a button never stays stuck.

### 3D mice

A **3Dconnexion SpaceMouse** shows up by itself when you use it: a puck with its cap pushed the way the view moves, an arc for orbit, an arrow for pan, arrows for zoom, and its three keys (Menu, Fit and a numbered key) lit when pressed. The keys list reads *3D Mouse orbit*, *3D Mouse pan*, *3D Mouse zoom*, *3D Mouse Fit*. Blender does not tell add-ons the values a SpaceMouse sends, so ScreenVisor reads what it did to the view.

### Pen and tablet

When Blender receives events from a graphics tablet, the drawn mouse becomes a **pen** over a tablet for a few seconds: the tip lights when it touches (left click), the lower barrel button is the right click and the upper one the middle click. Choose **Pen** as the mouse style to keep it.

### Trackball

**Trackball** draws a large ball between two tall buttons; the ring around the ball lights while the pointer moves or the wheel turns.

## Your own presets

Any change to a look can be saved: **+** next to the preset list asks for a name. Built-in presets never change; yours appear after them in the list and in the gallery.

**Save and Share** (Style ▸ Expert) writes the current look to a `.json` file and reads one back. A file looks like this (shortened):

```json
{
  "format": "screenvisor-style",
  "version": 1,
  "name": "My channel",
  "values": {
    "font_family": "PLEX_SANS",
    "font_size": 22.0,
    "key_style": "CAPSULE",
    "mouse_style": "HAIRLINE",
    "accent": [0.55, 0.58, 1.0, 1.0],
    "anchor": "BOTTOM_LEFT",
    "margin_x": 32.0
  }
}
```

Missing settings take their default value, unknown ones are ignored, and values out of range are brought back into range, with a note in the Info bar. The full list of settings and their ranges is in [The panel](panel.html#expert-settings).
