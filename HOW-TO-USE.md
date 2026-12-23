# How to use the Style Vault

You do not need to be a programmer. You need a prompt, a recipe file, an AI
agent that can write code, and three free tools on your computer.

## The chain, in one line

Copy prompt + recipe from this GitHub -> paste to your AI agent (Maddy's is
Muse; any coding-capable agent works) -> agent writes code -> you run the
code -> Short renders as an MP4 -> you post it.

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

## Step by step, every Short

1. Pick a style. Open its file in `prompts/` and its recipe in `styles/`.
2. Copy the prompt. Swap the parts in [square brackets] for your topic.
   Keep the first sentence exactly as it is: **"Give me runnable Python code
   using Pillow and ffmpeg... Reply with code only, no image, no GIF."**
   Without it, ChatGPT may give you a GIF instead of code. A GIF is low
   quality, has no voice and is not reusable. Code gives a sharp vertical
   MP4 you can re-run and control.
3. Paste the recipe file contents and the prompt to your AI agent. The recipe
   is just a text file of style rules; giving it first keeps the style
   consistent. Maddy's agent is Muse; any coding-capable agent works.
4. The agent writes the code. It will be long and complicated. That is fine:
   you do not need to read or understand it. Save it as a `.py` file
   (for example `my_short.py`) if your agent does not run it for you.
5. Run the code: `python my_short.py` in the terminal, in the folder where
   you saved it. It renders the Short frame by frame and produces an MP4.
6. **If it errors:** copy the whole error message, paste it back to your
   agent with "fix this error and give me the full corrected code", save the
   new version, run again. Repeat until it runs. This loop is normal, even
   for programmers.
7. Watch the finished Short in full. If a part looks basic, say exactly which
   part and ask for that part to be fixed. Do not accept a slideshow.
8. Add your voiceover and clean, static subtitles that match your words
   exactly. No flashing karaoke subtitles, no progress bar.
9. Post it. For the next episode, swap the topic, run the same code again.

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
