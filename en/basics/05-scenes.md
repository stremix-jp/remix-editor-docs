# 5. Marking Scenes

Before drawing any curves, decide where in the audio the motion goes and what kind of motion it is. In this lesson you listen to the audio, put **pivots** (markers on the time axis) where the scene changes, and learn to **select a range for each scene**.

## Listen through and find the boundaries

First, listen to the audio from start to finish. Any of these three is a scene boundary.

| Listen for | Examples |
|------------|----------|
| Where motion starts or ends | The start of the action, a break, the end |
| Where speed or strength changes | The tempo picks up, the motion gets stronger |
| Where there is no motion | Dialogue, lead-in, afterglow |

There is no need to divide it finely at first. Start with large scenes and add boundaries as you work.

## Placing pivots

1. Play the audio
2. Press **P** when the scene changes. A pivot is placed at the playback position at that moment, and playback continues
3. If the position is off, drag the pivot in the playhead area at the top of the curve editor

A pivot is shown as a round marker in the playhead area and a vertical line in the curve editor. You can place as many as you like.

| Action | Result |
|--------|--------|
| **P** | Place a pivot at the current playback position |
| **Shift + P** | Move to the next pivot |
| **Ctrl + Shift + P** | Move to the previous pivot |
| Click a pivot, then "Remove Pivot" on the toolbar | Remove that pivot |

Pivots are saved in the Remix file too, so they are still there when you continue later.

## Selecting a scene's range

1. Press **Shift + P** to move to the pivot at the start of the scene you want to work on
2. In the curve editor, **Shift + drag** from that pivot to the next one
3. Turn on loop in the footer and play to check that the selected range matches the scene

If the scene is too short to select easily, zoom in with the mouse wheel first. Lesson 6, "Generating Waveforms", starts with this range selected.

![Pivots placed, with one scene's range selected](../images/13-pivots.png)

## If you have a transcript or a list of scenes

If you have a transcript or a list of scenes as a CSV, you can load it as **section data**. A table then appears at the bottom of the screen, and clicking a row selects its range. The CSV format and how to use it are in the [Reference on section data](../08-sections.md). You can make a Remix without it.

## What to do in this lesson

Listen through the audio once and place a pivot at each scene boundary. Then step through them with **Shift + P** and decide which scenes get motion and which do not.

## Next

[6. Generating Waveforms](./06-generate.md)
