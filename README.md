# Maddy's Style Vault

Five Shorts. Five completely different styles. Zero AI video generator.

This is the free prompt + recipe pack from the Maddy Decodes video
"My AI Agent Makes ANY Style of Viral Shorts With Code (No Video Generator)".

## The 5 steps (exactly as shown in the video)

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

**Prompt wording matters.** Every prompt here starts: *"Give me runnable
Python code using Pillow and ffmpeg... Reply with code only, no image, no
GIF."* Skip that and ChatGPT may hand you a GIF: low quality, no voice, not
reusable. Code gives you a sharp vertical MP4 you can re-run and control.

**What is a recipe?** A simple text file of style rules (in `styles/`) that
you give your agent before it writes code, so the style stays consistent
every episode.

## The 5 styles

| Style | Best for | Prompt | Recipe |
|---|---|---|---|
| Blocky Game | Game-style hooks, endless episodes | [prompts/blocky-game.md](prompts/blocky-game.md) | [styles/blocky-game.md](styles/blocky-game.md) |
| 3D Explainer | Science and history facts | [prompts/3d-explainer.md](prompts/3d-explainer.md) | [styles/3d-explainer.md](styles/3d-explainer.md) |
| Facts + Map | Countries, cities, routes | [prompts/facts-map.md](prompts/facts-map.md) | [styles/facts-map.md](styles/facts-map.md) |
| Cartoon Story | Family stories, cliffhangers | [prompts/cartoon-story.md](prompts/cartoon-story.md) | [styles/cartoon-story.md](styles/cartoon-story.md) |
| Premium Tech | AI, apps, products, sponsors | [prompts/premium-tech.md](prompts/premium-tech.md) | [styles/premium-tech.md](styles/premium-tech.md) |

## How to use it

Start with [HOW-TO-USE.md](HOW-TO-USE.md): free setup (Python, Pillow,
ffmpeg) at the top, then the step-by-step chain and what to do when code
errors (paste the error back to your agent).

## Why code? Honest advantages and disadvantages

**Advantages**

- **Write once, run forever.** Once code is written, re-running it with
  changes costs no tokens, no credits and no generation limit. Changes cost
  nothing to render. Tokens are only spent when the agent writes/fixes code.
- Cheap, reusable and consistent: same style, same characters, every episode.
- Full control of every frame. No weekly video cap.

**Disadvantages**

- First-time setup takes a little effort (all free, guide above).
- Code can error; the fix loop is pasting the error back to your agent.
- Realistic talking people are better with AI video or filming yourself.
- Nobody can promise a Short will go viral. Topic, title, thumbnail and the
  first two seconds still decide.

## Honest notes

- Check your facts before you post. A pretty Short with a wrong fact is
  still wrong.
- Make original versions. Do not copy other creators' characters, logos or
  exact videos.
- The code shown in the video is simplified so it is readable on screen.
  Just follow the 5 steps; your agent handles the code.

## About

I'm Maddy, a data scientist. AI and tech, decoded simply, without the hype.
Watch on YouTube: @MaddyDecodes

New styles get added here as the vault grows. Which style should we build next?
