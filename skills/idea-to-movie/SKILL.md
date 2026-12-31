---
name: idea-to-movie
description: Use to turn an idea, story or topic list into a cinematic image, GIF or short movie made by code: story, storyboard, words on screen, one finished scene, all scenes, sound, final cut.
---

# From idea to movie

This skill runs the whole production. Two others do the craft, so load them when they are there: blender-film-modeling builds the models and shots, film-quality-render judges the look.

A stunning picture without a story is a screensaver. A clear story with weak pictures feels like a list of facts. Settle the story on paper first, because a changed sentence is free and a changed scene costs a render.

## For one image

Do steps 1 and 2 in a few lines, skip to step 5, and deliver a PNG. One image shows one moment: decide what just happened and what is about to happen.

## The steps

### 1. Theme in one sentence

Ask or decide: who watches, where it plays (big screen, web, phone), how long, with or without a voice, and what they should feel and remember. Write the theme as one sentence that can be true or false, such as "The same ocean gives a different answer to every tool". Every scene must serve it.

### 2. Story

- Someone wants something, something stands in the way, a choice is made, and something has changed at the end.
- Let the theme drive the plot. If it only appears in the last seconds, rebuild the story.
- First and last picture mirror each other: same framing, different meaning.
- Write a table: scene, time, place, what happens, what we feel, what changes.
- One place at a time. Mark every change of place, and keep them few.

### 3. Give each idea a picture that acts it out

- Choose an animal, object or action that really does what the idea does. A grouper that sends fish two ways explains routing better than a fish with a label.
- One idea, one picture. Similar ideas need pictures that look different.
- Processes are chains: show every step, in order, with one example carried through all of them.
- With many topics: 15 to 20 close-ups carry the story, the rest pass by behind them. Work out honestly how many names can be read in the running time.

### 4. Words on screen

- Name, then one plain line of 6 to 12 words on what it is and what it's good for, then a small correct drawing of the real thing if that helps.
- About 3 seconds for a short line. Something that passes in one second gets its name only.
- Test: give only the name and line to a reader who doesn't know the subject and ask what it means. Rewrite every one they get wrong.
- Words sit on their own layer, so that a clean version and other languages come from the same film.

### 5. Look for what's silly

Go through the story as a tired viewer who wants to laugh. Check: above or below water, day or night, up and down, size, where people and boats are, fresh water or sea, what animals really do, who holds what, whether something appears twice or from nowhere, and whether the ending harms characters we came to like. Then ask a fresh reviewer the same. List what you changed.

### 6. Plan for approval

Put it in one PDF: theme, story table, storyboard of 12 to 20 pencil sketches with times, one page per scene with words and pictures, a page that ticks off everything the user asked for, one picture in the final look, and the choices that only the user can make, each with your pick. Render no scene before the user says yes.

### 7. One finished scene first

- Pick the scene that shows the look best. Make it complete: movement, light, words and sound.
- Have reviewers who don't know the plan score it beside the user's own reference.
- Show it and wait for the user's notes before drawing the rest.
- Time one frame, multiply, and say how long the whole film takes. If that's too long: smaller picture sharpened afterwards, fewer samples with a denoiser, fewer close-ups, or 12 drawings a second for slow scenes.

### 8. All scenes

- Keep a table: scene, frames, state, reviewer's score, open faults.
- There is always a cut that plays from start to end, with sketches where scenes are missing.
- Save frames one by one, skip those that exist, and store them where a restart can't lose them.
- Draw the scenes that carry the story first.
- A creature that stays weak after five rounds goes further back or into silhouette.

### 9. Sound

Quiet background for the place, a few sounds tied to what we see, and silence at the worst moment. Use sounds you make in code or files whose licence allows it. Without a voice, the film must work with the sound off as well.

### 10. Cut and deliver

Trim the start and end of every scene until it hurts. Then:

```
# cut.txt has one line per scene:  file 'scene_01.mp4'
ffmpeg -f concat -safe 0 -i cut.txt -c copy film_silent.mp4
ffmpeg -i film_silent.mp4 -i sound.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -af loudnorm=I=-16:TP=-1.5 -shortest film.mp4
ffmpeg -i film.mp4 -vf "fps=1,scale=320:-1,tile=4x4" -frames:v 1 sheet.png
ffmpeg -i film.mp4 -vf "fps=12,scale=1200:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" -loop 0 film.gif
```

All scenes need the same size, frame rate and codec for the first command. A GIF of more than about 20 seconds gets very large, so make loops of single scenes, and use the MP4 for the whole film.

Look at the contact sheet for black, frozen or wrong frames, and compare the length with the plan. Deliver: MP4, short loops, a clean version without words, and the scene files.

## Working with the user

- Send one picture or clip early and often. Say what to look at.
- When a new idea comes in, say where it goes and what gives up its seconds.
- Keep a list of everything they asked for, and check the plan against it before each version.

## Be honest

- Say what looks filmed and what still looks computer-made, with the reviewers' scores.
- Tests on AI readers aren't tests on people. Say which one you did.
- Name what you couldn't check, such as sound in the room or playback on another device.
- No logos, known characters, copied footage or real people's faces.
