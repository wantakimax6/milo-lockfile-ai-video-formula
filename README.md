# Milo Lockfile Formula

[![make.fun · u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![rank](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/wantakimax6/milo-lockfile-ai-video-formula/rank.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![reward](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/wantakimax6/milo-lockfile-ai-video-formula/reward.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)

A compact, repeatable formula for AI animation video for the [Best AI Video Formula for Animation — Lock Character, Sound & Quality](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804) bounty on make.fun. The program writes one formula (997 characters, within the 1–1000 gate) to `/output/entry.txt`, where an AI judge compares entries two at a time on clarity and repeatability, character lock, sound design, and visual quality.

## The idea

Most formulas list the locks in prose. This one pins them in a machine-readable file: `locks.json` holds every constant — character sheet, seed 90210, reference image, voice ID, music, LUT — and the prompt template reads from it, so a creator rerunning the formula tomorrow gets the same cat, the same voice, and the same look in every scene. A drift rule and a rerun test say exactly how to prove it.

## The formula

> MILO LOCKFILE FORMULA — same cat, voice, look.
> LOCK: locks.json pins char, seed 90210, ref, voice, music, LUT.
> CHAR: Milo, small orange tabby, big green eyes, blue knitted scarf, verbatim; ref milo_ref.png, seed 90210.
> TEMPLATE: '[CHAR] [ACTION], [SETTING], Pixar 3D, 9:16, 24fps, [CAM], seed 90210'. NEG: morph, limbs, flicker, text.
> TOOLS: Flux.1 > Pika 2.2 img2vid 5s, motion 4/10, CFG 6 > ElevenLabs > Suno > DaVinci; QC frame0 vs ref.
> SOUND: Milo=milo-soft-02 (stab .55, sim .8), same meow always; rain -21dB, piano 66bpm A minor -16dB, duck -6dB, master -14 LUFS.
> QUALITY: 1080x1920 24fps Pixar 3D warm 3200K slow moves LUT LanternWarm.
> S1: Milo walks alone in rain, lantern unlit, dolly-in.
> S2: lantern lights warm gold, rain turns to sparkles, push-in, piano enters.
> S3: Milo shares light with friends under one big umbrella, crane-up.
> CARRY: last frame N = first frame N+1; only ACTION changes. DRIFT: same seed+ref, motion 3/10. RERUN: regen S1 tomorrow; scarf/eyes/light must match ref.

It applies the formula scene by scene to the bounty's example story, *Milo the Orange Cat and the Rain Lantern*, and ends with how consistency carries from one scene to the next.

## How it runs

```sh
python3 main.py
```

It writes `entry.txt` to `$MAKEFUN_OUTPUT_DIR` (or `/output` by default), validates the 1–1000 character gate first, and reads the file back to confirm the bytes match. No network, no dependencies, no build step.
