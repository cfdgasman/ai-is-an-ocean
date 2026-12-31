# Prompts for the 10 steps

Replace the words in [square brackets]. Copy the `gifs` folder into the folder you work in, so that Claude can look at the GIFs.

- **To make a picture or a 3D model in Claude Code:** paste the full prompt first. Then use the step prompts one at a time and look at the result after each.
- **To make a picture in an AI image tool:** use the short prompt at the end. There, the steps become words about the subject, light and lens.

## The full prompt

```
Build a realistic 3D model of [a pelican on a wooden post at sunset] in Blender with Python, and render a picture that a stranger would take for a photo.

Use the Step GIFs in the gifs folder as a guide to the method. Extract several frames from each one and look at them, because the first frame alone doesn't show the step. Follow the method. Don't copy the pelican, unless that is my subject.

Work in this order, and show me a picture after each step:
1. Plan the shot: subject, lens, light, and the one thing to notice.
2. Build the body from its real parts, with working joints.
3. Add the fine detail as real geometry: hair, feathers, scales or fibres.
4. Trace light with enough rays to remove the grain.
5. Let light shine through thin parts.
6. Use a real lens: focus on [the eye], soft background, motion blur.
7. If there is water, make every light effect come from one wave surface.
8. Finish it like film: soft highlights, a little softness, fine grain.
9. Give the picture to a fresh reviewer that hasn't seen your code. Fix the two worst faults, then use a new reviewer. Stop when two reviewers score everything 8 out of 10, or after five rounds.
10. Render the final picture, or a short moving shot.

Finish this one subject before you start another. Tell me before installing anything or starting a long render. Tell me plainly what still looks computer-made. Save the .blend file, a .glb model and a PNG.
```

A .glb file holds the shape, joints and basic colours. Hair, light and film finish stay in the .blend file, unless the hair is turned into geometry first.

## One prompt for each step

### Step 1: The whole method
```
Before you build anything, write the plan for one shot of [subject]: what it does, lens in mm, distance, where the focus is, where the main light comes from, what is blurred in front and behind, and the one thing the viewer should notice. Then list the steps from simple shapes to the finished picture.
```

### Step 2: Build the body
```
List the real body parts of [subject] with their sizes as a share of body length. Build each part, join them with joints that bend the way the real ones do, and keep the feet fixed while the body moves. Break the symmetry a little. Show it in plain gray from three sides, with no colour, so that I can judge the shape.
```

### Step 3: Grow the hair
```
Cover [subject] with real [hair / feathers / scales], not a painted texture. Start with one strand and show it to me. Then vary the length, direction, thickness and colour, and let the strands form clumps. For a close-up of a furry animal use 50,000 to 150,000 hairs, fewer on the face and legs. Show the whole subject and a close-up.
```

### Step 4: Follow the rays
```
Render with path tracing (Cycles). Make one small test with few rays per dot and one with many, and show me both. Choose the lowest number where fine detail stays clean at full size. Use the graphics card if there is one, and tell me which device was used and how long one picture takes.
```

### Step 5: Let light through
```
Find every thin part of [subject]: wings, petals, ears, fins, hair, leaves. Let light pass through them and scatter inside, and put a light behind the subject so that it shows. Render with and without this, side by side.
```

### Step 6: Look through a lens
```
Set up a real camera: [100 mm macro], f/[4], focus exactly on [the eye]. Blur the background and one soft shape in front. Use a 180-degree shutter, so that fast parts blur when they move. Show me one picture with everything sharp and one through the lens.
```

### Step 7: Make the water
```
Make one moving wave surface. Everything else must come from that same surface: the bend in the view, the light pattern on the sea bed, the light shafts and the reflections. Under water, let red fade first and distance turn blue, and add small drifting particles.
```

### Step 8: Add the film finish
```
Finish the picture like film, in this order: a filmic view (AgX), soft highlights with a faint glow, very slight softness, a gentle colour balance, then fine grain. Keep each step small. Show before and after, and check at full size that no hair or fine detail is smeared.
```

### Step 9: Find and fix mistakes
```
Start a new reviewer that sees only the picture, not the code or your opinion. Ask it: "Would this pass as a real photo? Score shape, surface, light, camera, and how it sits in the scene, from 1 to 10. List the five things that give it away, worst first." Fix only the two worst, render again, and use a new reviewer. Keep a table of rounds, scores and changes. To find a cause, switch things off: render with 3% of the hair, plain gray, or one light.
```

### Step 10: The finished shot
```
Make a [4-second] shot in which [subject] [does one simple thing]. Heavy things move slowly, nothing starts or stops at once, and there is always a little movement, such as breathing or wind. Show me a small preview first. Save frames one by one so that the render can resume. Check neighbouring frames for jumps, then give me an MP4 and a GIF that loops.
```

## Short prompt for an AI image tool

```
Photograph of [a pelican standing on a wooden post by the sea], every single feather visible, fine plumes on the neck, evening light shining through the thin skin of the bill. Low sun from behind and to the right, soft fill from the sky. 85 mm lens, f/2.8, sharp focus on the eye, dark waves and a pink sky softly blurred in the background. Natural colours, soft highlights, fine film grain. Slightly imperfect: a worn wing edge, uneven plumes, dry salt on the legs.
```

What to change first when it looks fake: name the light direction, name the lens, and add one imperfection.
