<p align="center"><img src="docs/banner.png" alt="Kelvara banner" width="100%"></p>

<h1 align="center">Kelvara</h1>

<p align="center"><b>Kelvara Light: a complete lighting studio for Blender in one sidebar tab.</b><br>
A Blender lighting add-on and light manager that keeps every lamp, preset and world setting in one place: control all lights from a single list, set color by real Kelvin temperature, apply studio lighting and three point lighting presets, switch HDRI or sky in seconds, rebalance Blender light groups in a light mixer and place a highlight exactly where you click. Works with Cycles and EEVEE.</p>

<p align="center">
<img src="docs/badges/blender.svg" alt="Blender 4.2+">
<img src="docs/badges/platform.svg" alt="Windows x64">
<img src="docs/badges/license.svg" alt="License">
<img src="docs/badges/built-by.svg" alt="Built by Kelvara">
<img src="docs/badges/kelvin.svg" alt="Kelvin color temperature">
<img src="docs/badges/engines.svg" alt="Cycles and EEVEE">
</p>

<p align="center"><a href="../../releases/latest"><img src="docs/badges/download.svg" alt="Download" height="56"></a></p>

<p align="center">
<a href="#install-and-create">Install</a> ·
<a href="#what-kelvara-does">What it does</a> ·
<a href="#features">Features</a> ·
<a href="#screenshots">Screenshots</a> ·
<a href="#your-first-lighting-setup">First setup</a> ·
<a href="#panel-reference">Panel reference</a> ·
<a href="#faq">FAQ</a> ·
<a href="#how-it-works-inside">How it works</a>
</p>

---

## Install and create

1. Download `kelvara.zip` from [Releases](../../releases/latest).
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP (do not unzip it), enable **Kelvara**, then open **3D Viewport → N → Kelvara**.
4. In **Presets**, pick a starting rig such as **Three-Point** or **Product White** and click **Apply Preset**.
5. Open **Light Manager**, select the **Key** light and drag **Temperature** and **Power** until the shot feels right.

The release bundle targets Windows x64 with Blender 4.2 or later. Switch the viewport to **Rendered** shading while you light, so every change in the Kelvara tab shows up immediately.

---

## What Kelvara does

Lighting is where a render either comes alive or falls flat, and it is also the part of Blender that is the most scattered. Light power lives in one editor, color in another, the world in a third, light groups somewhere in the view layer properties, and finding the one lamp that blows out the highlight means clicking through the outliner object by object.

Kelvara pulls all of that into a single **Kelvara** tab in the 3D Viewport sidebar. You see every light of the scene in one list, you change what matters (temperature, power, size, spread, shadows) without leaving the viewport, and you can solo or mute any lamp to understand what it actually adds. On top of that sit ready-made lighting rigs, a fast HDRI and sky switcher, a light mixer built on light groups and a click-to-place tool for highlights.

The goal is simple: get from an unlit model to a convincing, well-balanced image in minutes, and keep the scene easy to adjust later.

### Who it is for

- **Product and packshot artists** who need clean studio lighting, controlled reflections and repeatable setups for a whole catalogue.
- **Archviz artists** switching between daylight, overcast and evening moods on the same interior.
- **Lookdev and material artists** who want neutral, consistent lighting rigs to judge shaders.
- **Character and illustration artists** who shape mood with rim lights, color contrast and hard spots.
- **Students** learning lighting: the light budget, key to fill ratio and solo buttons make cause and effect obvious.

---

## Features

### Light Manager: every light in one list
- All lamps of the scene (Area, Spot, Point, Sun) in one sortable list with type filter.
- **Solo** and **Mute** per light to see exactly what each lamp contributes.
- Power, size, spread, shadow and camera visibility right in the sidebar.
- Select, duplicate and aim lights without hunting through the outliner.

### Kelvin color temperature
- Set the color of any light by **Kelvin temperature** from 1,000 K (candle) to 20,000 K (deep blue sky).
- A live color strip shows where the light sits between warm and cool.
- Mix warm keys with cool rims the way real photographers do, with numbers you can repeat.

### Lighting presets
- 14 built-in rigs: **Three-Point**, **Clamshell**, **Golden Hour**, **Rim Drama**, **Overcast**, **Product White** and more.
- Presets scale and rotate to fit your scene, so they work on a ring and on a car.
- Save the current lighting as your own preset and reuse it across projects.

### Sky & World: HDRI and procedural sky
- Point Kelvara to a folder of HDRI files and browse them with previews.
- Rotation and strength sliders that do not require opening the shader editor.
- Procedural sky with sun elevation, rotation, air, dust and ozone, optionally linked to a sun lamp.

### Light Groups and Light Mixer
- Kelvara creates light groups from your lamps automatically.
- The **Light Mixer** view shows each group as its own image with exposure and tint controls.
- Rebalance the lighting after rendering, write group passes to EXR, then **Bake Mix to Lights** to push the result back into the scene.

### Spot & Gobo
- Cone angle, edge blend and soft size for spot lights.
- Gobo pattern library (window blinds, leaves and more) with scale and rotation.
- **Look Through** a spot to aim it like a camera.

### Aim & Place
- **Place Highlight**: click a surface and the selected light moves so its reflection lands exactly there.
- Diffuse and shadow modes for placing a bright patch or a shadow edge.
- Aim at 3D Cursor and Aim at Selected for quick adjustments.

### Scene Light Budget
- Light count, brightest lamp, **key to fill ratio**, world strength and clipped pixel percentage.
- A quick sanity check before you send a long render.

---

## Screenshots

**Light Manager with a warm key, neutral fill and cool rim**
<p align="center"><img src="docs/01-light-manager.png" alt="Kelvara Light Manager in the Blender sidebar" width="100%"></p>

**Golden Hour preset applied in one click**
<p align="center"><img src="docs/02-lighting-presets.png" alt="Kelvara lighting presets" width="100%"></p>

**Procedural sky and HDRI browser**
<p align="center"><img src="docs/03-sky-and-hdri.png" alt="Kelvara Sky and World panel" width="100%"></p>

**Light Mixer: four light groups balanced after rendering**
<p align="center"><img src="docs/04-light-mixer.png" alt="Kelvara Light Mixer with light groups" width="100%"></p>

**Spot with a window blinds gobo for a low-key mood**
<p align="center"><img src="docs/05-spot-and-gobo.png" alt="Kelvara Spot and Gobo panel" width="100%"></p>

**Place Highlight: click the vase and the key light moves to reflect there**
<p align="center"><img src="docs/06-place-highlight.png" alt="Kelvara Place Highlight tool" width="100%"></p>

---

## Your first lighting setup

A short walk-through on a simple still life (a vase, a sphere and a bottle on a plinth):

1. **Start clean.** Delete the default light, open **3D Viewport → N → Kelvara** and switch the viewport to Rendered shading.
2. **Apply a rig.** In **Presets**, choose **Three-Point**, keep **Target: Scene** and press **Apply Preset**. Three area lights appear, already aimed at the scene center.
3. **Set the mood with temperature.** In **Light Manager**, set the Key to about 5,200 K, the Fill to 6,500 K and the Rim to 7,800 K. Warm front, cool edge: the objects separate from the background.
4. **Balance the ratio.** Watch **Scene Light Budget**. A key to fill ratio around 3:1 gives soft but readable shape; push it higher for drama.
5. **Shape the reflection.** Open **Aim & Place**, choose **Reflection**, click **Place Highlight** and click the shoulder of the vase. The key light moves so the highlight lands there.
6. **Try a different world.** In **Sky & World**, switch to **Sky**, set the sun to 22° and compare. Or open your HDRI folder and preview a few environments.
7. **Fine-tune after rendering.** Render once, open the **Light Mixer** and drag exposure per group. When it looks right, click **Bake Mix to Lights**.
8. **Save it.** Press **Save Current as Preset** to reuse the setup on the next product.

---

## Panel reference

| Panel | What it controls |
|---|---|
| **Light Manager** | List of all lights, sort and filter, solo and mute, temperature, power, size, spread, shadows, select, aim and duplicate |
| **Presets** | Built-in and saved lighting rigs, target (selection or scene), scale, rotation and intensity, replace or add to existing lights |
| **Sky & World** | HDRI, procedural sky or flat color, rotation, strength, sun elevation and rotation, link to sun lamp, HDRI folder browser |
| **Light Groups** | Automatic groups, Light Mixer with exposure and tint per group, EXR passes, Bake Mix to Lights |
| **Spot & Gobo** | Cone angle, edge blend, soft size, gobo pattern, scale and rotation, Look Through |
| **Aim & Place** | Place Highlight (reflection, diffuse, shadow), keep distance, track target, Aim at Cursor, Aim at Selected |
| **Scene Light Budget** | Light count, brightest light, key to fill ratio, world strength, clipped pixels |

---

## FAQ

**Does Kelvara work with EEVEE?**
Yes. Light Manager, Kelvin color, presets, Sky & World, gobos and Place Highlight work in both Cycles and EEVEE. The Light Mixer uses light groups, which are a Cycles render feature.

**Will a preset delete my lights?**
Only if **Replace existing lights** is enabled. Otherwise the preset is added next to your lights, and you can solo or mute either set.

**Can I use my own HDRI collection?**
Yes. Point the HDRI folder field to any folder with .hdr or .exr files. Kelvara builds the previews once and keeps them.

**Does Kelvin temperature change the light power?**
No. Temperature only sets the color, so you can warm up or cool down a lamp without losing the exposure you already balanced.

**Do I need to unzip the download?**
No. Install the ZIP directly with Install from Disk.

**Does it need administrator rights or extra software?**
No. It is a regular Blender extension.

---

## How it works inside

- Kelvara is a Python extension registered through the standard Blender extension manifest. All controls live in one sidebar category and are drawn from Blender's own UI layout system, so they follow your theme and scale.
- Light Manager reads lights directly from the scene data and writes changes back to the light data blocks, so everything stays undoable with Ctrl+Z and is saved with the .blend file.
- Kelvin temperature is converted to RGB with a blackbody approximation and written to the light color; the original temperature is stored as a custom property so the slider always shows the real value.
- Presets are stored as small JSON descriptions (light type, relative position, power, size, temperature). On apply, positions are scaled by the bounding box of the target and rotated around its center.
- Sky & World builds a compact world node tree (environment or sky texture, mapping, background) and exposes only the useful inputs.
- Light Groups uses the view layer light group feature. The Light Mixer composites group passes with per-group exposure and tint, and Bake Mix multiplies those values back into the lamps.
- Place Highlight casts a ray from the view into the scene, reads the surface normal at the hit point and mirrors the view direction to find where the light must sit for its reflection to land there.

---

## Compatibility and limitations

- Blender 4.2 or later, Windows x64.
- Cycles and EEVEE; Light Mixer and EXR group passes need Cycles.
- Very large scenes with hundreds of lights are supported, but the list is easier to read with the type filter on.
- Gobo patterns use a texture on the spot light, so they render in Cycles and show as an approximation in EEVEE.

---

SEO keywords: blender lighting addon, blender light manager, studio lighting blender, blender hdri switcher, kelvin color temperature blender, three point lighting blender, blender light groups, light mixer blender, product render lighting blender, blender lighting presets, cycles eevee lighting, blender extension lighting
