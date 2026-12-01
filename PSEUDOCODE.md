# Pseudocode

Plain-language pseudocode for the moving parts. It isn't the real code. It shows the logic.

---

## Hero wash stages
```
p = scroll progress through the pinned hero, 0..1
STAGES = Dust 0 · Foam 0.04 · Rinse 0.22 · Dry 0.62 · Shine 0.80     // 100% at 0.94
clean = clamp((p - 0.04) / 0.9)
meter = max(clean, handWipedCoverage)
uniforms: foamAmount(p), rinseFront(p) (x from nose to tail), dryAmount(p), shineSweep(p)
```

## Paint shader (car-local, no UVs)
```
pos = car-local position; axis = the normal's dominant axis; uv2 = pos projected on the other two axes
dust  = film(uv2) * (horizontal ? high : low) + dripLines(vertical panels) + spotRings + grime(low y)
foam  = clumpy noise, growing with foamAmount
rinse = cleared where pos.x is behind rinseFront; a wet sheen band just behind the front
dirt  = dust * (1 - rinsed) * (1 - handMask(pos))
base colour = mix(paint, dustColour, dirt); then foam on top
specular: base specular killed under dust; clear coat dulled but present
shine: a bright band sliding across at shineSweep
```

## Hand wipe
```
mask = canvas texture (left half: side projection, right half: top projection)
on pointer drag over the car:
    hit = raycast the paint mesh
    stamp a soft brush into the mask at the hit's car-local coords
    spawn a glint sprite at the hit
coverage = stamped area / precomputed paint footprint (per cell, presence not density)
```

## Water beads
```
grid of cells in the tangent plane (4 size classes, different densities)
for the nearest drop in each class:
    d = distance to the drop centre / radius
    if d < 1:
        n = sphere-cap normal; mirrored = flip n   // the lens shows the scene upside down
        colour = brighter, more saturated paint on the side away from the light
        rim = dark ring as d -> 1; highlight = one specular spot on the light side
    else if d < 1.2: soft contact shadow
rollers: a sparse lattice sliding downhill, with a thin wet trail behind
```

## Swirl marks
```
split = divider x on screen; corrected if fragment.x < split
swirled side:
    for a few pad centres: scratch = concentric arcs (+ stray hairlines); keep the strongest + its tangent
    spread the reflection perpendicular to the tangent
    lit = the spread reflection hits a bright light  -> rings around highlights
    add haze
count = round(3400 * (1 - splitProgress))
```

## Comparator on the door
```
panel = door (or bonnet) outline measured by raycasting the body
overlay mesh shares the paint geometry, masked to the panel rect
seam = plane through the camera and the on-screen handle line  -> projects exactly under the divider
left = aged factory paint; right = the selected treatment's finish
tests (water / scratch / chip / sweep) animate on both halves at once
```

## Recolour wipe
```
on swatch pick:
    newColour = swatch
    tween wipePos from nose (-0.03) to tail (2)
    in the shader: colour = pos.x < wipePos ? newColour : oldColour, with a bright line at the edge
```

## Tune flames
```
stage 1..6 -> figures, curve, studio tint
"Rev it": rpm ramps; at the limiter -> pops: flame sprites + sparks at the exhaust, a short heat haze
audio (only if enabled): an oscillator + noise for the engine, short bursts for the pops
```
