# How to use the Style Vault

You do not need to be a programmer. You need a prompt, a recipe file, an AI
agent that can write code, and three free tools on your computer.

## The chain, in one line

GitHub Style Vault prompt + recipe -> change the blanks [topic] [character] [goal] [colours] -> paste into your AI agent chat -> agent writes code -> save Python file and run it -> MP4 renders -> update in plain English and re-run, no tokens.

## Setup first (free, one time only)

The code does **not** run with nothing installed. It needs **Python**,
**Pillow** (draws the frames) and **ffmpeg** (turns frames into an MP4).
All three are free. This is the main first-time hurdle; after this, every
re-run is free and instant.

### 1. Python

- **Windows:** go to python.org, download Python, run the installer. On the
  first screen, tick **"Add python.exe to PATH"**, then Install.
- **Mac:** go to python.org, download the macOS installer, run it.
  (Or, if you use Homebrew: `brew install python`.)

### 2. Pillow (copy-paste this one command)

Open a terminal (Windows: search "Command Prompt" or "PowerShell";
Mac: open the Terminal app) and paste:

```
python -m pip install Pillow
```

On some Macs the command is `python3 -m pip install Pillow`. Use whichever
one does not say "command not found".

### 3. ffmpeg

- **Windows:** in PowerShell, paste `winget install ffmpeg`, then close and
  reopen the terminal. (No winget? Download from ffmpeg.org and follow its
  Windows instructions, or ask your agent to walk you through it.)
- **Mac:** with Homebrew, paste `brew install ffmpeg`.
  (No Homebrew? Install it from brew.sh first, or ask your agent.)

### 4. Check it worked

Paste these into the terminal, one at a time:

```
python --version
python -c "import PIL; print('Pillow OK')"
ffmpeg -version
```

You want a version number from the first and third, and `Pillow OK` from the
second. If `python` is not found on a Mac, try `python3` in all three.
If anything fails, copy the exact error message, paste it to your AI agent,
and ask: "How do I fix this on Windows/Mac?" Then follow its steps.

## Step by step, every Short: the 5 steps

1. **Get it free on GitHub.** Open this Style Vault and open a style's
   prompt file (`prompts/`) and its recipe file (`styles/`). The recipe is
   a simple text file of style rules: size, movement, pacing, where the
   text goes.
2. **Change the blanks in the prompt**, in plain English:
   `[topic]` `[character]` `[goal]` `[colours]`. You are not stuck with
   the example in the video. Blocky Game example: the hero running to a
   flag becomes a **robot** running to **treasure**, topic **saving
   money**, **night colours**. Same style, completely your content.
3. **Paste the prompt + recipe into your AI agent chat.** Start with:
   *"Give me runnable Python code, code only, no image, no GIF."* Any
   coding-capable agent works.
4. **Run the code.** Your agent writes the code; save it as a Python file
   (for example `my_short.py`) and run it with free **Python + Pillow +
   ffmpeg** (one-time setup in [HOW-TO-USE.md](HOW-TO-USE.md)). The code renders
   your Short as a sharp 720x1280 MP4. If it errors, paste the whole error
   back to your agent and ask it to fix it. That loop is normal.
5. **Update it later.** Pick another recipe from the Style Vault, or tell
   your agent in plain English: *"Make it night, swap the character,
   bigger text, faster timing, keep my recipe."* It updates the code, you
   re-run it, and your new version renders. Re-running costs **no tokens,
   no credits and no generation limit**. Tokens are only spent when your
   agent writes or fixes code.

Save your prompt and recipe as your blueprint, so next time you only swap
the topic. Write once, update anytime, run forever.

Then watch the finished Short in full, add your voiceover, and post it. For the next episode, swap the topic and run the same code again.

## Write once, run forever

Once the code is written and working, re-running it with changes costs **no
tokens, no credits and no generation limit**. Changes cost nothing to render.
You only spend tokens when your agent writes new code or fixes an error.
There is no weekly video cap on code you run yourself.

## Rules that keep quality high

- Real movement in every scene. No slideshows, no basic stick figures.
- Proper characters and backgrounds for story styles.
- Big, readable text. Viewers watch on phones. 720x1280 vertical MP4.
- Hook in the first two seconds. Cliffhanger or question at the end.
- Honest titles. Clickbait packaging is fine, fake claims are not.

## Honest disadvantages

- **First-time setup** (above) takes a little effort.
- **Code can error.** Use the paste-the-error-back loop in step 6.
- **Realistic people talking to camera** are better with an AI video
  generator, or filming yourself.
- **No viral promise.** Nobody can guarantee views. Topic, title, thumbnail
  and the first two seconds still decide.
- **Facts are yours to check.** A pretty Short with a wrong fact is still wrong.
