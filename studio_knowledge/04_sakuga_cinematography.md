# Sakuga: camera, screen axis, rhythm

## The 180-degree rule
Imagine a line between two subjects. The camera stays on one side of it, otherwise a character seems to turn around between two cuts. In a fight the axis may move with the action if the move is continuous, or after a neutral shot on the line. Every shot therefore writes down `subject_side` and `facing_direction`; they flip only after a shot marked `axis_reset_neutral_shot`.

## Shot size
Two shots of the same subject in a row need a visible change of size (wide, medium, close-up, extreme close-up). Almost equal sizes look like a mistake.

## Anticipation, impact, follow-through
- **Anticipation:** the wind-up before the action.
- **Impact:** two or three high-contrast frames of contact.
- **Follow-through:** recoil, sliding, dust.

One shot covers only ONE of these. "Swings the sword, hits and jumps back" is three shots.

## Lens and movement
- 24 mm with a crash zoom: impact, shock, reveal.
- 35 mm with a slow dolly-in: rising tension.
- 85 mm with shallow focus: intimate dialogue.
- Orbit: power awakening, hero moment.

## Rhythm: `shot_role`
- **`INSERT_MACRO`** (0.8 to 1.6 s): hands, eyes, an object. No screen axis of its own.
- **`SYMBOLIC_MATCH_CUT`** (0.8 to 1.5 s): a shape or light that joins two states.
- **`PILLOW_ENV`** (1.5 to 2.5 s): a quiet place without a character; room to breathe (ma).
- **`PRIMARY_ACTION`** (2.0 to 4.5 s): the character's action, strict screen axis.
- **`REACTION_HOLD`:** a short reaction.

Four or more shots of 4 s or longer in a row without an insert, reaction or match cut is theatre rhythm, not anime rhythm; the check warns about it.

## The long hold at the peak
Shot lengths in anime are not even: a short core of about 2 to 4 s and a few very long shots. After a steady pulse, ONE shot three to four times longer at the emotional or tactical peak gives it weight. Known names for this are pillow shot, ma, tome-e and yoin. Not every scene needs one.

## `render_tier`: the frozen photo test
`PARALLAX_FREE` takes ONE FROZEN PHOTO and only moves the camera over it. It costs nothing.
`HIGGSFIELD_SAKUGA_1080P` (any paid video model) is required when ANYTHING in the picture changes, also in a one-second close-up without a person:
1. a body or face moves: a hand rises, eyes open, a head turns, someone speaks;
2. fire, liquid, light or a screen changes state;
3. an object is touched, lifted, dropped or broken.

- Free: "Motionless wide shot of wet roofs at dusk; slow pan right."
- Free: "Motionless macro of a cold coffee cup; slow push in."
- Paid: "Close-up of a boy raising his hand toward the pot." A photo cannot raise a hand.
- Paid: "A dying spark bursts into a steady flame." A photo cannot light a fire.

## Colour condition: `condition`
One of `normal` (default), `night`, `dusk`, `backlit`, `flashback`, `emotional_high`, `danger`. When it is not `normal`, both are required:
- `color_delta`: a short explicit change ("-15% saturation, colder blue rim light"), not a mood;
- `story_trigger`: the event that causes it.

Never invent a condition the scene does not support.

## Must not
Change WHAT happens. It only decides HOW it is filmed.
