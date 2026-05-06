The creater is working on another project at the moment, This is also in the WIP Pipeline. 




# Kontenter

Kontenter is an independent product for turning scripts, narration, reference images, and brand rules into short informative videos.

The goal is simple: give Kontenter the context for an idea, and it helps create a timed visual explainer that can be merged with audio and posted online.

Kontenter is not a Kaptain tool or a feature inside another project. It is its own product and repository.

## What It Does

Kontenter is planned as a content-generation workflow for educational and informative social media videos.

You provide inputs such as:

- a script
- an audio narration file
- optional reference images
- optional topic context
- a `rules.md` file that describes the visual style, brand rules, pacing, colors, fonts, and constraints

Kontenter creates:

- a timed storyboard
- simple conceptual visuals
- stick-figure or diagram-style animations
- generated or adapted visual assets where useful
- captions or on-screen labels
- a silent video aligned to the narration timing
- a final video after merging with audio

The first target is not cinematic AI video. The first target is useful, recognizable, controlled explainer content.

## Why This Exists

Short-form social platforms reward clear, useful, repeatable content. Informative videos can perform well when they explain one idea quickly, have a strong hook, and use visuals that make the concept easier to understand.

Kontenter is built around that idea.

Instead of producing random AI-generated clips, Kontenter should act like an AI director plus a deterministic animation engine. The AI plans the scenes, but the renderer follows structured rules so the output stays consistent with the creator's brand.

Example:

```text
Input:
"Explain autoencoders in 60 seconds."

Output:
A vertical video with simple diagrams, stick figures, arrows, captions, and timing aligned to the narration.
```

## Product Direction

Kontenter should support videos like:

- AI and machine learning explainers
- coding concepts
- startup or product education
- science and engineering concepts
- business or productivity lessons
- social media mini-lessons
- branded recurring series

The intended style is controlled, simple, and clear:

- stick figures
- arrows
- diagrams
- labels
- simple icons
- image pans and zooms
- branded colors and typography
- minimal clutter

The product should make complex topics feel easier to understand without relying on visually noisy filler.

## Core Workflow

The planned pipeline:

```text
script/audio/images/rules.md
  -> transcription or timestamp alignment
  -> scene planning
  -> storyboard JSON
  -> animation rendering
  -> silent video
  -> audio/video merge
  -> final social video
```

The output should be editable by segment. If one scene is wrong, the user should be able to regenerate only that scene instead of rebuilding the whole video.

## `rules.md`

Kontenter should use a `rules.md` file as the design contract for each creator or brand.

Example:

```md
# Brand Rules

Aspect ratio: 9:16
Background: off-white
Main colors: black, yellow, cyan
Line style: hand-drawn stick figure, 4px stroke
Text: max 6 words on screen
Avoid: realistic humans, photorealism, clutter, dark cyberpunk styling
Animation: simple, educational, smooth, no flashy transitions

Characters:
- Teacher: round head, glasses
- Student: simple stick figure, curious posture
```

Every generated storyboard and rendered scene should be checked against these rules.

## Possible Technical Building Blocks

Kontenter can be built using accessible tools:

- FFmpeg for video/audio merging and encoding
- WhisperX or aeneas for aligning narration with text
- Manim for math, diagrams, arrows, and conceptual animations
- Remotion for React-based programmatic video generation
- MoviePy for simpler Python video composition
- Blender for scriptable 3D or advanced animation when needed
- ComfyUI or Stable Diffusion workflows for optional generated assets

The early version should prefer deterministic rendering over full AI video generation. This keeps costs lower, makes output easier to control, and protects brand consistency.

## MVP

The first usable version should focus on:

1. Accepting a script, audio file, reference images, and `rules.md`
2. Producing a timestamped storyboard
3. Rendering simple scenes as a silent video
4. Merging the silent video with the original audio
5. Exporting a vertical social-ready MP4

The first visual style can be intentionally narrow:

- 9:16 vertical format
- simple stick figures
- diagram animations
- arrows and labels
- captions
- branded color palette

## Future Ideas

Possible later features:

- connect to Konvertex for text-to-speech generation
- reusable character profiles
- saved brand profiles
- scene-by-scene editing
- visual style presets
- batch generation for multiple scripts
- automatic title and caption suggestions
- social platform export presets
- A/B testing hooks and first scenes
- optional AI image or AI video generation per scene

## Current Status

Kontenter is at the product planning stage.

This repository starts with the product concept and README. The next step is to define the first MVP workflow, choose the rendering stack, and create a minimal prototype.
