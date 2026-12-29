# Video prompt: seven slots and joining shots

Every physical fact you leave out is one the model guesses, and it guesses differently in every shot. So every prompt has all seven slots, short, 60 to 80 words together (plus the visual anchor):

1. **`[CAMERA & LENS]`** angle, movement, focal length.
2. **`[SUBJECT & SCREEN AXIS]`** side of the screen and facing direction, taken from the shot, never invented again.
3. **`[SINGLE ACTION TRAJECTORY]`** strictly ONE physical action.
4. **`[SECONDARY PHYSICS]`** coat, hair, sparks, dust.
5. **`[LIGHTING & PALETTE]`** direction and colour of the main light, hex codes. If something glows, name the one source and add: `localized emissive glow strictly confined to the named light source only; matte non-glowing skin, hair and clothing; no character body aura`.
6. **`[ENVIRONMENT LOCK]`** the place, the same words in every shot of the scene.
7. **`[STABILITY CONSTRAINTS]`** fixed proportions, clean linework, no text, no subtitles, no UI.

Never name a real studio, director or artist and never write "in the style of". Describe the technique instead.

## Joining shots
**Continuous action:** the exact last frame of one clip is the first frame of the next.

```bash
ffmpeg -sseof -0.04 -i shot_01.mp4 -frames:v 1 shot_01_last_frame.png
```

**New angle:** do not copy the frame. Carry over the end pose, the side of the light and the facing direction, so the same phase of movement continues from a new angle.

If the video model accepts a start picture AND an end picture, give both: that is the most reliable way to get the movement between them.

## Must not
Send a prompt with an empty slot. The missing fact comes from the shot or the settei sheet, never from a guess.
