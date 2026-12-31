---
name: "film-quality-render"
description: "Use when a picture, animation or film of animals, objects, water or landscapes made by code (Blender, Cycles or a custom renderer) must look like a real film and not like computer graphics."
---

# Film-quality render

The goal is a frame that a stranger takes for a photo or a film still. Code can get close, but only with depth: one subject at a time, detail as real geometry, and many rounds of looking and fixing. A long list of quickly drawn items always looks like toys.

## Rules that decide the result

1. **One hero first.** Finish one subject to the bar before starting a second. Show it to the user and wait for their yes before drawing the rest.
2. **Few heroes, many extras.** Choose 10 to 20 subjects for full treatment. Everything else swims by small, blurred, in a school or in silhouette. If the user asks for more heroes, say what it does to quality.
3. **Never judge your own work alone.** A fresh reviewer who hasn't seen the code or your opinion scores every round (see Review).
4. **Say what isn't good enough.** Never call a picture film quality because the code ran. If five rounds don't pass, say so and offer another route: silhouette, distance, a different subject or a professional model the user supplies.
5. **Use your own code and free material.** Don't copy code without a licence, or logos and characters. Never sign up for or pay for anything.

## Step 1: Check the machine

- Look for a graphics card: `nvidia-smi` on Windows or Linux. On a Mac with Apple silicon, Cycles uses Metal.
- Find Blender: `blender --version`, or in Python `pip install bpy` with a matching Python version. Ask before installing anything on the user's computer.
- In Cycles choose OPTIX, CUDA, HIP, METAL or CPU, whichever is really there, and print the device that was used.
- Render one finished-quality frame and time it. Multiply by the number of frames and tell the user before a long job. Without a graphics card, plan stills or a very short film.

## Step 2: Write the shot, not the object

For each shot write down: subject, what it does, lens in mm, distance, f-stop, where the focus is, where the key light comes from, what is out of focus in front and behind, and the one thing the viewer should notice. A hero fills a third or more of the frame at least once.

## Step 3: Build from anatomy

- List the real parts before modelling, with proportions as ratios of body length. A pelican: long pouch with folds, hooked bill tip, bare skin round the eye, S-shaped neck, layered wing feathers, short scaly legs, webbed feet.
- Use reference photos if the user gives some. Otherwise say the anatomy is from general knowledge.
- Build one continuous body with muscle and bone showing through. Balls, tubes and cones joined together are the main cause of the toy look.
- Break symmetry: a turned head, uneven weight, one worn or bent part, different left and right sides.

## Step 4: Detail as geometry

| Surface | What it needs |
|---|---|
| Fur, down | 50,000 to 150,000 strands for a close hero, in clumps, with length, direction and color varying. Thin it on face and legs, because too much hair there looks like plush. |
| Feathers | Separate feathers in overlapping rows that follow the feather tracts, each with a shaft, barbs, a slight curl and a few splits. |
| Fish skin | Overlapping scales with size falling toward head and tail, a wet clear layer, a silver layer below, thin see-through fins with rays. |
| Whale, shark | Smooth skin with scars, fine grooves, barnacles or parasites, blotches at several sizes and soft highlights. |
| Eyes | A clear cornea over a deeper iris, a dark wet rim and a small sharp reflection of the light. |
| Rope, net | Twisted strands along curves, frayed fibres, sag from simulation, knots, wet dark parts. |
| Wood, metal | Bevelled edges, scratches where hands touch, rust under bolts, salt and dirt in corners. |
| People | Hardest of all. Use silhouette, backs, distance or gloved hands. |

Every surface needs variation at three sizes: large (color patches), medium (folds, dents) and small (pores, fibres). A single flat color or a perfect edge gives it away.

## Step 5: Light and air

- One main light with a clear direction, a weaker fill from the sky or surroundings, and a rim light from behind for hair, feathers and fins.
- Let light through thin parts: subsurface scattering in skin, transmission in fins, leaves and membranes.
- Underwater: red fades first, distance fades to blue, light shafts and the moving light net on the seabed come from the same water surface, and particles drift past the lens.
- Above water: haze with distance, spray, wet surfaces, a sun that is really in the reflections.
- The subject must touch its world: contact shadows, bounce light, ripples, sand stirred up.

## Step 6: Camera and finish

- Real lens and aperture, shallow depth of field for close shots, a 180-degree shutter for motion blur.
- Soft foreground and background shapes. Never a subject floating in front of an empty gradient.
- Filmic view transform (AgX in Blender), no pure white or black areas, slight softening, faint glow on highlights, light grain.
- Denoise with albedo and normal passes, then look at 100% for smeared detail. If hair or feathers smear, use more samples.
- Labels are added afterwards as a separate layer: small, thin, one at a time.

## Step 7: Motion

- Move from the body's mechanics: a spine wave for fish, slow heavy beats for a whale, weight shifts before a step. Heavier means slower.
- Small constant movement: breathing, eye, fins, wind. Nothing starts or stops at once.
- Check motion on strips of neighbouring frames, and print joint positions per frame to find jumps that stills hide.

## Review: every round

Save the full-size picture and 100% crops of the head, the main surface and the place where the subject meets its world. Start a reviewer with a fresh context (a subagent if there is one). Give it only the pictures and this text:

> Would this pass as a frame from a big-budget film or a real photo? Score 1 to 10 each for: shape and anatomy, surface detail, light, camera, and how it sits in the scene. List the five things that give it away, worst first, and what a real one would show instead. Be strict: 8 means most people would believe it.

- Pass: every score 8 or more from two separate reviewers.
- Not passed: fix the two worst faults only, render again, and use a new reviewer.
- To find a cause, switch things off: render with 3% of the hair, plain grey material, or one light.
- Keep a table: round, scores, worst faults, what changed. Show the user the first and the latest picture side by side.

## Common faults and their cause

| It looks like | Usual cause |
|---|---|
| Plastic toy | One smooth surface, uniform highlight, no small detail |
| Clay figure | No pores or fibres, no see-through light, soft folds only |
| Plush | Too much or too even hair, above all on the face and legs |
| Game graphics | Everything in focus, no haze, hard edges |
| Sticker on a background | No contact shadow, bounce light or matching blur |
| Wire mesh net | Equal straight lines, no sag, no twist |

## Before a long render

1. The user has approved a still of each hero and the shot list.
2. A small preview of the whole film (about 640 x 360) has been looked at as a contact sheet.
3. Frames are saved one by one and the job can resume.
4. The time per frame is known, and the user has been told the total.

## Before delivery

- Check frame count, size and length. Look for black, frozen or flickering frames, and look at a contact sheet of the final file.
- Say what wasn't checked, such as motion watched at full speed, sound, or playback on another device.
- Give the film, a still, the source, and a short note on what still looks computer-made.