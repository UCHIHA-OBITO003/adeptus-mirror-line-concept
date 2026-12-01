# Adeptus Mirror Line Concept — car-wash & detailing studio website (making of)

A one-page website for **Adeptus Detailing**, a car detailing studio. You scroll, and the car gets washed on screen: dust → foam → rinse → dry → shine, under a hex-light studio ceiling. Then come water beading in macro, swirl marks erased with a drag, a PPF-vs-ceramic comparator painted onto the car's own door, a paint and wrap picker, a tune section with exhaust flames, and booking.

![Foam stage](screenshots/02-foam.png)

This repo shows **how it was made**: screenshots of every section, the prompts used to build each part, the process, and pseudocode for the effects. The source code is private.

| | |
|---|---|
| **What** | Static one-page site with one real-time 3D car that every section reuses |
| **Stack** | Vite · TypeScript · three.js (MeshPhysicalMaterial + shader patches) · postprocessing · GSAP · Lenis · Web Audio |
| **Built with** | Claude Code, driven by short prompts and screenshots, one section at a time |
| **3D** | One car model. Every effect (dust, foam, rinse, beads, swirls, recolour) is a shader on its paint. No videos, no baked frames |

**Read next:**
- [PROMPTS.md](PROMPTS.md): the prompt for every section, plus the follow-up "fix this" prompts
- [HOW-WE-MADE.md](HOW-WE-MADE.md): the process, the decisions, and what was hard
- [PSEUDOCODE.md](PSEUDOCODE.md): how the moving parts work, in plain pseudocode

---

## Screenshots

### 1. Hero: a dusty car
The car arrives dusty: a pale film on the flat panels, drip lines down the doors, water-spot rings and road grime low on the body. A "Restored 0%" meter waits for you to scroll.
![Dusty](screenshots/01-hero-dusty.png)

### 2. Foam
Scroll and snow foam builds up over the car. You can also drag across the car to wipe it clean by hand.
![Foam](screenshots/02-foam.png)

### 3. Rinse
A rinse front sweeps from nose to tail, with water sheeting behind it. The meter counts up.
![Rinse](screenshots/03-rinse.png)

### 4. Dry and shine: 100%
A shine sweep runs over the clean paint. The paint picker at the top recolours the car with a wipe from nose to tail.
![Shine](screenshots/04-shine-100.png)

### 5. Beading: "Water has nowhere to hold"
A macro shot of ceramic-coated paint: round water beads, each one a tiny lens that shows the hex ceiling upside down, plus a few rollers that leave wet trails.
![Beading](screenshots/05-beading-macro.png)

### 6. Swirl correction: "Every swirl, erased."
Drag the divider. On one side, rotary-buffer swirl rings show around every highlight. On the other side the paint is a clean mirror. A counter shows the swirls left.
![Swirl](screenshots/06-swirl-correction.png)

### 7. See the difference
A PPF-vs-ceramic comparator painted straight onto the car's door or bonnet. Press anywhere to move the split. Water, scratch, stone-chip and light-sweep tests run on both halves.
![Compare](screenshots/07-see-the-difference.png)

### 8. Choose your finish
Paint and wheels, with gloss and matte colours and sample prices.
![Wrap](screenshots/08-choose-your-finish.png)

### 9. Tune
Six stages, sample figures, a power curve, and exhaust flames with sound.
![Tune](screenshots/09-tune.png)

### 10. Book
Pick a car type, choose services, pick a date and time, and a live total updates.
![Book](screenshots/10-book.png)

### 11–12. On a phone
<p>
<img src="screenshots/11-phone-foam.png" width="300" alt="Phone foam">
<img src="screenshots/12-phone-swirl.png" width="300" alt="Phone swirl">
</p>

---

## Made with Claude Code
Every section began as a short prompt to Claude Code. Each one was then improved through several rounds of "here's a screenshot, fix this". The prompts here are the recipe. They'll get you a good first version, not this exact site. The paint shader maths and the tuned values stay with us.

**More half-baked builds and breakdowns on Instagram: [@adeptus.studio](https://instagram.com/adeptus.studio)**

---

Inspired by Vantrex's Mirrorline concept.

*3D car: based on "Porsche GT3 RS" by Black Snow / supercarmodels (Sketchfab), CC BY 4.0, materials re-tuned. Studio HDRI from Poly Haven (CC0). Car makes are trademarks of their owners. All prices and figures on the site are samples. The text in this repo is licensed CC BY-NC 4.0.*
