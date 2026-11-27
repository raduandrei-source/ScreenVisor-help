---
layout: page
title: Tutorials and shorts
---

ScreenVisor does not record video: your screen recorder does (OBS Studio, ShareX, the Xbox Game Bar, QuickTime…). ScreenVisor draws on the screen what the recorder captures, and writes the files you need when you edit.

## A landscape tutorial

1. In Blender: **Start**, pick a look, and in **Show** choose what the viewers need. For beginners keep **Menu Path** and **Shortcut** on: they learn where a command lives, not only its keys.
2. Start your recorder on the Blender window or the whole screen.
3. In **4 Record**, press **Record** and wait for the 3-2-1.
4. Work at your normal pace. Add **Chapter Title** (**Shift Alt H**) at each new part of the lesson.
5. **Stop and Write Files**, then stop the recorder.

Sizes follow the height of the Blender window: a look that reads well on a 1080p recording reads the same on a 4K screen recorded at 4K and scaled to 1080p. **Spotlight** (Show ▸ Attention) darkens the editors you are not working in, which helps on busy layouts.

## A vertical short

1. **3 Short Visor ▸ Close the Visor**. Choose **9:16** (Shorts, Reels, TikTok) or **4:5** (Instagram feed).
2. Place the frame over your object with **Move Frame**, or turn on **Follow Mouse**.
3. In Style, the **Short** layout keeps the keys and cards above a phone's bottom bar. **Size in Visor** (Style ▸ Expert ▸ Layout) makes everything larger inside the frame. Archivo Narrow, a narrow font, fits more on a vertical frame.
4. Record the whole screen as for a tutorial, then crop the video to the frame when you edit.

<figure class="video"><video src="{{ '/media/screenvisor-short.mp4' | relative_url }}" poster="{{ '/media/short-poster.jpg' | relative_url }}" controls muted loop playsinline preload="none"></video><figcaption>This short was cropped to the visor's frame: 1080 × 1920, 30 fps. Inside the frame are the chapter title, the cards with menu paths and values, the keys and the mouse.</figcaption></figure>

The frame is drawn only to compose the shot; nothing is cropped or recorded by ScreenVisor. To crop in your editor, use the position of the frame on the screen; a full-screen recording of a 2880 × 1480 window with a 9:16 frame of 1281 px height gives a 720 × 1281 crop, scaled to 1080 × 1920.

## The files after a recording

**Stop and Write Files** writes five files (four if Keys Subtitles is off; one less if there were no chapters). The times count from the end of the 3-2-1 countdown: in your editor, line up the start of the subtitles with the frame where the countdown ends (or set **Video Starts Earlier By** before recording, if your recorder starts earlier).

**Subtitles of the commands** (`…_actions.srt`):

```
1
00:00:00,000 --> 00:00:02,950
[ Blocking out the shape ]

2
00:00:03,120 --> 00:00:06,050
Scale  ·  S
Z ×3
```

**YouTube chapters** (`…_chapters.txt`), to paste into the video's description:

```
0:00 Blocking out the shape
0:42 Bevel and subdivide
1:35 Materials
```

**Shortcuts used** (`…_shortcuts.md` and `.csv`): every command once, with its shortcut, menu path, how many times it was used and when it was first used. Paste it under the video so viewers can practise.

## Good habits

- Pause half a second after each command: the card stays on screen for about three seconds and viewers read it.
- Type values instead of dragging when you want the viewers to repeat them: typed numbers appear on the card (*Scale · Z · 1.5*).
- Use the menus now and then even when you know the shortcut: the card shows both, and beginners learn where things are.
- Keep **Mouse Always On** in shorts: the drawn mouse is a steady reference in a small frame.
- Text typed into fields (names, searches) is never shown. Typing in the Text Editor and the Console shows as *Typing* unless **Typed Text** is on.
