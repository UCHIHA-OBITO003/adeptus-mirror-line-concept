# Adeptus Mirror Line Concept — Prompts

These are the prompts, one per section, written the way we gave them to Claude Code: short and specific, usually with a screenshot attached. Every first build was followed by a few "fix this" rounds. The useful ones are listed too.

They give you the recipe. Pasting them in will get you a good first version of a site like this one, not this exact site.

---

## 0. Brief (first message)

> Build a one-page website for "Adeptus Detailing", a premium car detailing studio. Vite + TypeScript + three.js, GSAP + Lenis. Dark studio look: black floor with soft reflections, a hexagon LED ceiling, a red sports car. Fonts: a light high-contrast serif for headlines with one red italic word ("Bring back the *mirror.*"), a clean grotesk for body, a mono for counters. Nav: Process, Coating, Correction, Wraps, Wheels, Tune, Pricing, and a red "Book a detail" pill. One real-time 3D car is reused by every section; the camera moves to each section's shot. Every effect has to be done on the car's paint in a shader. No videos.

## 1. Studio and paint

> Studio: hex-tile ceiling lights reflected in the car, a dark glossy floor, an HDRI for fill. The paint is MeshPhysicalMaterial with a clear coat: deep candy red that gets darker and more saturated at grazing angles, metal flake for metallics, very subtle orange peel. The only white reflections should come from the clear coat.

Follow-ups:
> The red looks pink on the bonnet. The ceiling is too bright on it, so make the base deeper for that shot.
> The hex reflections read as a wireframe. Add a touch of clear-coat roughness so they melt into soft glows.

## 2. Hero: the wash (scroll)

> Pin the hero. Scroll progress drives five stages shown on a bar at the bottom: 01 Dust, 02 Foam, 03 Rinse, 04 Dry, 05 Shine, with a "Restored %" meter. Dust: a fine pale film, thickest on horizontal panels, drip lines on the doors, water-spot rings, grime low on the body, with the paint still visible under it. Foam builds up in clumps. A rinse front sweeps nose to tail with water sheeting behind it. Dry, then a shine sweep. The paint has no UVs, so do everything in car-local space.

Follow-ups:
> Let me drag on the car to clean it by hand too. Raycast the pointer, stamp a mask, add glints where I wipe, and count it toward the meter. On phones, vertical swipes must still scroll.
> The dust looks like grey paint. Make it a powder: kill the base specular under it, but keep a dulled clear-coat sheen showing through.

## 3. Beading macro

> Camera close on the bonnet. Ceramic-coated paint with water beads: round sphere-cap drops in four size classes, measured in the surface's tangent plane so they don't stretch on slopes. Each drop is a lens: a bright refracted core, a dark rim, a contact shadow, and one crisp highlight. A few rollers slide down and leave a wet trail. Headline "Water has nowhere to hold", with stats that count up.

## 4. Swirl correction

> A screen-space divider over the car. Left = corrected (mirror paint). Right = swirled: concentric rotary-buffer scratch arcs around a few pad centres, plus stray hairlines. Each scratch only lights up where it crosses the reflection of a light, so you get the classic hologram rings around every highlight. A counter shows the swirls left as you drag. Headline "Every swirl, erased."

## 5. See the difference (PPF vs ceramic)

> Paint the comparator onto the car's own door (or bonnet). The left half is factory paint after a year, the right half is the selected treatment (Ceramic, PPF Gloss, PPF Matte, PPF + Ceramic). The seam must sit exactly under the on-screen handle. Tests run on both halves at once: water, scratch, stone chip, light sweep. Press anywhere to move the split.

Follow-up:
> PPF Matte looks like carbon. It should look like satin paint.

## 6. Choose your finish / wheels

> Paint picker: gloss and matte swatches. Picking one recolours the car with a wipe line travelling from nose to tail. A wheels tab swaps the alloys. Show sample prices with a "sample pricing" tag.

## 7. Tune

> "Tuned to your signature." Six stages. Each stage updates HP / torque / 0–100 / top speed and a power curve. At the top stage the studio goes amber, there's heat haze over the rear, and "Rev it" fires exhaust flames and pops with Web Audio (tap for sound, off by default). All figures are labelled as samples.

## 8. Book

> "Your car, by appointment." Car type tabs (Coupe, SUV, Truck), service cards with prices, add-ons, date and time chips, a live total and a big red "Book now". Demo only.

## 9. Mobile and QA

> On phones: frame the car lower, a 2-row paint picker, a solid bar behind the Book button, and keep the comparator handle clear of the panel. Take headless screenshots of every section at 1440×900 and 390×844 after every change. Check the copy for words that sound cheap.

---

## What isn't in here (on purpose)
- The paint shader maths (dust, foam, rinse front, bead lens, swirl rings)
- The camera shots and the tuned values for each section
- The comparator's seam projection
