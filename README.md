<h1 align="center">Synfig Studio 1 6 - Open-Source 2D Vector Animation Suite for Windows 10/11</h1>

<p align="center"><i>Synfig Studio is a free animation program built around tweened vector artwork, skeletal rigging, and a layer-based compositor. It suits indie animators, motion designers, and students who want broadcast-style 2D animation without a subscription.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6f42c1?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Synfig Studio 1 6 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sandskybranch.github.io/synfig-studio-1-6/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Synfig Studio 1 6

Synfig Studio is an open-source 2D vector animation suite maintained by the Synfig project and the community around it. Unlike frame-by-frame drawing tools that ask you to redraw every pose, it generates the in-between frames from keyframes you place on vector shapes and layers, and it adds bone rigging and a compositing stack on top of that timeline.

The program was designed for the kind of animation work that mixes cutout characters, drawn props, and camera moves in one scene. On Windows it opens and saves its own `.sif` project files, imports vector formats such as SVG plus bitmap images and audio tracks, and exports to video, image sequences, and animated GIF. It sits comfortably next to a raster paint program for asset creation and a video editor for final assembly, and it does not require an internet connection to run.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 11 capable adapter | Dedicated GPU with 2 GB VRAM |
| Storage | 500 MB for install, plus space for renders | SSD with several GB free for frame caches |
| Project files | Synfig `.sif` / `.sifz` | Synfig `.sif` / `.sifz` with linked bitmap assets |

## What It Does

* Interpolates vector shapes between keyframes so positions, colors, outlines, and gradients animate without redrawing each frame.
* Rigs characters with a bone skeleton and binds artwork to it so a pose change moves the whole limb.
* Composites artwork across stacked layers with blend modes, masks, and group transforms.
* Syncs animation timing to imported audio by showing the waveform on the timeline.
* Imports SVG, bitmap, and audio files and converts vector artwork into editable Synfig layers.
* Renders projects to video, PNG sequences, and animated GIF with configurable quality settings.
* Saves projects as compressed `.sifz` files that keep artwork, timing, and rig data in one document.

## Why It's Useful

If you have ever tried to animate a character in a drawing app, you know the grind of redrawing the same pose dozens of times. Synfig lets you build the character once as vector shapes, attach bones, and then move the skeleton while the program fills in the motion. A walk cycle that would take an afternoon of drawing becomes a set of keyframes on a timeline.

Motion designers often need a quick animated logo or explainer clip and do not want a monthly subscription for it. Because Synfig is open source and runs offline, you can install it on a lab machine or a laptop, build the animation, render an MP4 or PNG sequence, and hand it to an editor without worrying about licensing seats.

The audio sync timeline is the quiet workhorse here. Lip sync and music-driven motion are much easier when you can see the waveform under your keyframes instead of counting frames by hand. Projects stay in a single editable file, so a scene can be revised weeks later without hunting for scattered assets.

## Getting Started

1. Download the Windows installer from the Synfig Studio releases page and run it, accepting the default install location.
2. Launch Synfig Studio from the Start menu and choose File > New to create a project at your target resolution and frame rate.
3. Open Edit > Preferences > Render and set the default output folder to a location on a fast drive with room for rendered frames.
4. Draw a simple shape with the Circle or Rectangle tool, then move the playhead and change a parameter such as position or color to create your first keyframe.
5. Press the play button on the timeline to confirm the shape animates, then use File > Render to export a short test clip.

## Common Tasks

**Animate a shape across the canvas.** Draw the shape on frame 0, set its position, move the playhead to the end frame, and change the position again. Synfig creates the tween automatically and you can adjust easing in the parameter panel.

**Rig a cutout character.** Import the character's parts as layers, add a Skeleton layer, and position bones over each limb. Bind the relevant layers to their bones with the Bone Link tool, then rotate a bone to test the rig.

**Sync animation to a voice track.** Import the audio file with File > Import, expand the Sound layer in the Layers panel, and use the waveform drawn on the timeline to place keyframes on mouth shapes or gestures.

**Render a finished scene to video.** Open File > Render, choose the target format, set the frame range and output filename, and press Render. For editing elsewhere, pick a PNG sequence instead of a single video file.

## FAQ

### Can Synfig Studio import Adobe Illustrator or After Effects files?
It imports SVG cleanly and converts vector paths into editable layers, but native `.ai` and `.aep` files are not supported. Export artwork to SVG from the source application first.

### Does Synfig Studio support onion skinning while I animate?
Yes. The canvas has onion skin controls that show previous and next frames as ghosted overlays, which helps when you are hand-tuning keyframes.

### Can I use my own fonts and bitmap textures in a project?
Yes. Installed system fonts appear in the text tool, and bitmap images can be imported as layers and transformed or masked like any other element.

### What file format should I use to save a project?
Save as `.sifz`, the compressed Synfig format, to keep the whole scene in one file. Plain `.sif` files are also readable but larger and easier to diff in version control.

## Notes

Synfig Studio is developed and distributed by the Synfig open-source project and its contributors. Windows is a trademark of Microsoft Corporation. This page is an independent description and is not affiliated with or endorsed by the Synfig project.