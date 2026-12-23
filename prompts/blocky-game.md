# Blocky Game

Best for: Game-style hooks, endless episodes.

**Recipe file:** [styles/blocky-game.md](../styles/blocky-game.md) - give this text file of
style rules to your agent first, so the style stays consistent.

## The chain (same for every style)

1. Copy this prompt + the recipe file above (free, from this GitHub).
2. Paste both to your AI agent (Maddy's is Muse; any coding-capable agent works).
3. The agent writes the Python code. You do not need to read it.
4. Run the code (needs free Python + Pillow + ffmpeg - see
   [HOW-TO-USE.md](../HOW-TO-USE.md)).
5. The Short renders as a sharp 720x1280 MP4.
6. Add voiceover + static subtitles, then post.

## Exact prompt used in the video

> Give me runnable Python code using Pillow and ffmpeg to make a 720x1280 vertical MP4 Short. Reply with code only, no image, no GIF. Follow the attached Style Vault recipe file exactly. Blocky game Short: hero jumps, collects coins, reaches the flag

## Make it yours: copy and swap

> Give me runnable Python code using Pillow and ffmpeg to make a 720x1280 vertical MP4 Short. Reply with code only, no image, no GIF. Follow the attached Style Vault recipe file exactly. Blocky game Short: [hero] jumps across [platforms / level theme], collects [coins / items], reaches [goal]. Bright blocks, layered mountains, clouds moving at different speeds, glowing hazard at the bottom, score counting up, camera following the hero. Real movement in every frame, no slideshow.

**Why the first sentence matters:** start with "Give me runnable Python code"
and say "code only, no image, no GIF", otherwise ChatGPT may hand you a GIF
instead of code. A GIF is low quality, has no voice and is not reusable. Code
gives you a sharp vertical MP4 you can re-run and control.

**If the code errors:** copy the whole error message and paste it back to your
agent with "fix this error and give me the full corrected code". Repeat until
it runs. That loop is normal.

**Write once, run forever:** once the code works, re-running it with changes
costs no tokens, no credits and no generation limit. Changes cost nothing to
render. Tokens are only spent when the agent writes or fixes code.
