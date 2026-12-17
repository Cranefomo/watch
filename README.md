# Touch the watch

Move across the watch and the parts fly apart, then go back into place.

Made by GPT-6.3 Astra from one prompt. For this page I added a hint, a link preview, a larger stone background and lighter graphics for slow phones.

Built with three.js (MIT license, included in index.html).

## Prompt

```text
Build an interactive mechanical watch movement in Three.js as a single HTML file. It should look like a macro product photo, not a game asset.

SCENE
Open-case watch lying on a warm light stone surface, three-quarter view from above, filling about 75% of a 1080x650 frame. No brand names or logos.

PARTS (every part is its own mesh)
- brushed steel case with polished bevels and a ridged crown
- main plate with circular graining, bridges with fine parallel stripes
- at least 14 brass and steel gears of different sizes with real teeth, spokes, axles and thickness
- balance wheel with a thin spiral hairspring
- mainspring barrel, 12 ruby jewels in gold settings, 16 blued screws with slots
- slim hour, minute and second hands
Bevel every visible edge so it catches light. No flat discs standing in for gears.

MATERIALS
Use MeshPhysicalMaterial. Give steel, brass, gold, blued steel and ruby different roughness and reflections. Generate brushed grain, micro scratches and roughness variation in code. Rubies need transmission and depth. Nothing should look like plastic.

LIGHT
Build a studio environment in code: one large softbox, two strip lights and dark cards for contrast in the metal. Soft contact shadows, ambient occlusion, ACES tone mapping, subtle bloom on highlights only.

MOTION
At rest the watch runs: meshed gears turn in opposite directions at speeds that match their tooth counts, the balance wheel swings, the second hand moves.

INTERACTION
When the cursor passes over the watch, nearby small parts lift and scatter away from it in 3D with their own weight and spin. Light screws fly further than heavy gears. The case and main plate stay in place. Once the cursor leaves, each part returns on a spring and lands exactly in its slot, then the watch starts ticking again. No parts passing through the stone.

QUALITY
Antialiasing, high resolution shadows, smooth 60 fps on an RTX 5060 Ti. No UI or text on screen. Before you finish, check the result from the starting camera and fix anything floating, overlapping or plastic looking. Return the complete file.
```
