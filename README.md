# 🧱 tobidasu - Turn Pixel Maps Into 3D Dioramas

[![Download tobidasu](https://img.shields.io/badge/Download-tobidasu-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AudiRamadyan/tobidasu/releases)

tobidasu is a plugin for the Godot 4 game engine that takes the flat, 2D pixel tile maps you already made and pops them out into three-dimensional dioramas. A single click — or a smooth animated switch — flips your scene between the classic 2D view and a fully extruded 3D view. Depth walls rise automatically from your tiles, layers stack into voxel-like blocks, and the whole thing animates so you can watch your world grow outward in real time.

This guide is written for everyday computer users. You do not need to know how to program. If you can download a file and open it, you can follow along.

## ✨ What tobidasu Does For You

Imagine you spent the afternoon building a charming little village in a 2D pixel tile map. Flat. Pretty. But flat. tobidasu reads that map and gives every tile height, so the grass becomes a raised field, the water sinks into a pool, and the castle walls actually stick up above the ground. The result is a diorama — the same kind of thing you would see in a museum display case, except it lives on your screen.

The plugin is built around an animated switch. When you press it, the camera tilts, the tiles slide upward, and your map visibly inflates from 2D into 3D. Press it again and everything folds back down. You can scrub that animation, slow it down, or let it run automatically as an intro sequence.

Because the 3D version is generated from your existing 2D data, you never have to model anything twice. One tileset, one map, two ways to view it.

## 🚀 Getting Started

Getting tobidasu onto your Windows computer is a quick download.

### Step 1 — Download

Visit this link to download the application:

**➡️ https://github.com/AudiRamadyan/tobidasu/releases**

That page lists the available releases of tobidasu. Pick the newest release listed at the top, then download the file attached to it. The link above is the official source, so it is always the safest place to get the current version.

### Step 2 — Put the plugin in the right place

tobidasu is a Godot 4 plugin, which means it works inside the Godot 4 editor. Once you have downloaded and unpacked the release, you will see a folder that contains the plugin's files. Copy that folder into your own project, in a subfolder named `addons`. If you do not have an `addons` folder yet, create one in the main folder of your project — the place where you see `project.godot` — and paste it there.

Your project folder should end up looking roughly like this:

- `project.godot`
- `addons/`
  - `tobidasu/`

### Step 3 — Switch it on

Open your project in the Godot 4 editor. From the top menu choose **Project**, then **Project Settings**, then the **Plugins** tab. You will see tobidasu listed with an off switch beside it. Tick that box and the plugin becomes active. A new toolbar button appears — that is your 2D ⇄ 3D switch.

### Step 4 — Try it out

Open a scene that contains a 2D pixel tile map. Press the tobidasu button. The diorama builds itself in front of you. Press it again to fold the world back into a flat map.

## 🔄 Using the 2D ⇄ 3D Switch

The animated switch sits on top of everything else tobidasu does, and it is meant to feel like a physical lever. A few things make it pleasant to work with:

- **Instant toggle.** A single press animates the whole map outward or inward. No manual rebuilding.
- **Adjustable speed.** Stretch the animation out for a cinematic reveal, or shorten it so it feels snappy during play.
- **Interruptible.** Change your mind halfway through and the animation reverses from wherever it currently is, instead of jumping.
- **Works at runtime.** You are not locked into the editor. Trigger the switch from your own game, so players can explore the same scene in 2D or 3D whenever they like.

## 🧩 Making Your Maps Diorama-Ready

Your existing pixel art works with tobidasu as it is. To get the best-looking results, a few small habits help:

- **Give every tile an identity.** Mark which tiles are solid ground, which are walls, and which should stay flat, such as a decorative floor pattern. tobidasu uses those markings to decide what rises and what does not.
- **Use a consistent tile size.** Clean pixel grids convert into clean blocks. Mixed sizes still work, but they may produce uneven steps.
- **Name your layers clearly.** A layer called "Ground" and a layer called "Buildings" is easier to reason about than "Layer 1" and "Layer 2". Layers translate into heights, so the order matters.
- **Keep pure colours crisp.** Pixel art reads well as a diorama when the edges stay sharp. Avoid blurry filters on the tiles you intend to extrude.

## 🎨 Why It Looks Like a Diorama

A diorama is not just a 3D version of a picture — it is a small, contained scene you can look at from an angle. tobidasu leans into that idea:

- **Extruded tiles.** Each tile gains thickness based on its assigned height, so the map becomes a solid object rather than a paper-thin plane.
- **Depth tinting.** Sides of raised tiles can be shaded slightly darker than their tops, which makes the shapes readable at a glance.
- **Tilted camera.** The camera rotates into an angled view when you switch to 3D, so you see the sides of those raised tiles.
- **Layered stacking.** Separate tile layers sit at different heights instead of overlapping invisibly, revealing the depth structure of your map.

## 📚 Best Uses For tobidasu

This plugin is a great fit for several kinds of projects:

- **Adventure games** that want a charming storybook world with a 3D twist.
- **Puzzle games** where flipping between viewpoints is part of the puzzle itself.
- **Level editors** that let designers sanity-check depth and sightlines before committing.
- **Trailers and menus** — the animated switch makes a fantastic title sequence backdrop.
- **Prototyping** — see how a 2D layout would feel in three dimensions without rebuilding it from scratch.

## 🔧 Tips For a Smooth Experience

- **Start small.** Test the switch on a tiny map of a few tiles before running it on your whole level, just so you get a feel for the timing and the look.
- **Keep a backup.** Save your project before experimenting with new height settings, then try different values until the diorama feels right.
- **Watch the layers.** If something looks like it is floating, check whether a decorative layer has accidentally been given a large height.
- **Read the tooltips.** Hover over the plugin's buttons in the editor and Godot will explain each setting in plain language.

## 🤝 Getting Help

If something does not behave the way you expect, the releases page is the place to start — it lists what changed in each version, and sometimes the answer is simply a newer download. If you still need a hand, describe what you did step by step and what you saw on screen. That kind of detail makes it much easier for someone to help you.

## 📎 Download Again

**➡️ https://github.com/AudiRamadyan/tobidasu/releases**

Visit this link to download the application whenever you need a fresh copy, or to check whether a newer version has arrived.

Keywords: 2d-to-3d, diorama, gdscript, godot, godot-addon, godot-plugin, godot4, pixel-art, tilemap, voxel