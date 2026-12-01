# How we made it

## 1. One car, every section
The whole site is one real-time 3D car in one studio. Each section moves the camera to a new shot and switches on a different effect in the paint shader. That keeps the page light (one model, one HDRI, two fonts) and makes it feel like one continuous film.

## 2. Everything happens on the paint
The car model has no UVs on its paint, so every effect is computed in **car-local space** using projections onto the dominant axis: dust, foam, the rinse front, the shine sweep, water beads, swirl marks, the recolour wipe and the hand-wipe mask. They are all patches to one MeshPhysicalMaterial, layered on the clear coat.

## 3. References → plan → build
- **References:** real detailing footage (snow foam, rinse sheeting, beading close-ups, swirl holograms under LED ceilings), and the landing-page concept credited in the README.
- **Plan:** a stage map for the hero (fractions of scroll progress for dust, foam, rinse, dry and shine) and a shot list for the sections.
- **Build:** one section at a time in Claude Code. After each one we took a headless screenshot at laptop and phone size and sent a "fix this" prompt. The paint took the most rounds.

## 4. What was hard
| Problem | What fixed it |
|---|---|
| Dust looked like grey paint | Treat it as a powder: no base specular under it, a dulled clear-coat sheen through it, and drip lines that are a little cleaner inside |
| Beads stretched on sloped panels | Measure the drops in the true tangent plane, rebuilding the dropped axis from the normal |
| Beads looked like white dots | Treat each one as a lens: mirror the normal for an upside-down ceiling, a dark meniscus rim and one crisp highlight |
| Swirls looked like noise | Each scratch only lights where it spreads a light's reflection, which gives rings around every highlight, as in real life |
| The red bleached to pink under the bright ceiling | A deeper base for the bonnet shot, with the grazing Fresnel clamped |
| The comparator seam didn't line up with the handle | Use a plane through the camera and the on-screen handle line, so the seam projects exactly onto the divider |
| Dragging to wipe blocked scrolling on phones | `touch-action: pan-y` on the wipe layer, so only horizontal drags paint |

## 5. Checks before each hand-off
- Headless screenshots of every section at 1440×900 and 390×844.
- Font-loaded checks, console-error checks and a "cheap words" scan of the copy.
- A live verification run on the deployed build.

## Tools
Claude Code (all of the code), Playwright (headless screenshots).
