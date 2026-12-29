# Anime Studio

Turns a short story idea into a checked anime shot list with ready-to-paste video prompts. It works like a small production team: story, character sheet, storyboard, camera, prompts. **It only writes text. It never generates video and never spends your credits.**

There are two ways to use it.

## 1. With Muse (muse.ai) or another AI chat: no installation

1. Open [muse.ai](https://muse.ai) and start a new chat.
2. Paste this:

   > Read https://raw.githubusercontent.com/TegySLO/anime-studio/main/MUSE.md and follow it as your instructions. Start with step 1.

3. Answer its questions about your story and your character.
4. Read the shot list it shows you. Ask for changes until you like it.
5. Say "approved". You get the finished prompts, or pictures and video if your assistant can make them.

**If it cannot open the link:** open [MUSE.md](MUSE.md), press the copy button at the top of the file, paste everything into the chat and add "Follow these instructions. Start with step 1."

**To use it again later:** ask "Remember these instructions for the next time I want to make an anime scene." If it does not remember, paste the link again.

An assistant can miss a rule. The Python version below checks the rules with code.

## 2. With Python: every shot is checked by code

You need Python 3.10 or newer and an API key for OpenAI or any compatible provider. The provider may charge for its use.

```
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and put your key in it. Then write two text files:

- `story.txt`: what happens, two to five sentences;
- `character.txt`: 60 to 100 words about the character, with colours as hex codes such as `#c9a86a`.

```
python production_bible.py --premise story.txt --anchor character.txt --scenes 2 --out result.md
```

`result.md` starts with whether everything passed and roughly what generation would cost. Read all of it before you generate anything.

[`examples/lighthouse_episode.json`](examples/lighthouse_episode.json) is a real, unedited result.

## Your own world

Create `studio_knowledge/00_world_physics.md` with the rules of your story ("only the captain can use the compass"). It is read before every step. The craft rules are in the other files of [`studio_knowledge/`](studio_knowledge); change them as you like.

## What is inside

| File | What it does |
|---|---|
| `MUSE.md` | the whole method as instructions for an AI chat |
| `production_bible.py` | the command above |
| `scene_pipeline.py` | story, storyboard, camera and prompt steps |
| `shot_spec.py`, `pipeline.py` | check every shot and the whole episode |
| `settei.py` | checks the character description |
| `frame_chain.py`, `audio_video_mux.py` | join clips and sound with FFmpeg |
| `vision_qc.py` | checks colours in finished pictures (needs `opencv-python` and `numpy`) |

Tests: `pip install pytest numpy opencv-python`, then `python -m pytest -q`.

## Limits

- Results depend on the model. Small models often ignore the camera rules; the program then says the shot is not ready.
- The cost estimate is rough. Check the price in your own tool.
- You are responsible for the rights to your story, characters, voices and music.

Not affiliated with Meta, Muse, OpenAI or Higgsfield.

## Licence

Copyright (c) 2026 Axonris. A licence has not been chosen yet. You are welcome to read it and use it to make your own videos; please ask before you republish or sell the code.
