# Maddy's Style Vault

Five Shorts. Five completely different styles. Zero AI video generator.

This is the free prompt + recipe pack from the Maddy Decodes video
"My AI Agent Makes ANY Style of Viral Shorts With Code (No Video Generator)".

## The chain (there is no magic button)

1. **Copy** a prompt + recipe file from this GitHub (free).
2. **Paste** both to your AI agent. Maddy's is Muse; any coding-capable
   agent works.
3. **The agent writes** the Python code. It is long; you never need to read it.
4. **Run the code.** It needs free Python + Pillow + ffmpeg (one-time setup
   in [HOW-TO-USE.md](HOW-TO-USE.md)).
5. **The Short renders** as a sharp 720x1280 MP4.
6. **Post it**, then swap the topic and run the same code again.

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
  The real code your agent writes will be much longer. That is normal.

## About

I'm Maddy, a data scientist. AI and tech, decoded simply, without the hype.
Watch on YouTube: @MaddyDecodes

New styles get added here as the vault grows. Which style should we build next?
