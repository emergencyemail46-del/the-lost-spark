# The Lost Spark

The Lost Spark is a gentle illustrated browser game about a creatively exhausted artist finding her way back through small acts of care, play, and observation. The experience is failure-free: each ritual restores Energy or Spark and gradually wakes the studio.

## Play online

[Play The Lost Spark](https://the-lost-spark.vercel.app) in a current desktop browser. No account, installation, API key, or credentials are required.

## Run locally

No install, build step, account, or API key is required.

```bash
cd LostSpark-Web
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a current desktop browser.

## Controls

- Click or tap the dialogue card, buttons, and illustrated room hotspots.
- Drag curtains, clothes, brushes, and drawing gestures with a pointer.
- In the Color Walk, click the path or use the arrow keys to move.
- Use `Tab` to reach interactive controls; `Enter` or `Space` activates focused controls and supported drawing interactions.
- Toggle sound from the game header.

## Current gameplay flow

The opening journal beat unlocks the illustrated studio. The player rescues the artist from the clothes pile, opens the curtains, rediscovers the sketchbook, and completes tactile room rituals involving coffee, the cat, a shower, and neglected brushes. Music unlocks a forgiving five-pose gesture-drawing dance ritual. Choosing an outfit and packing the art bag completes the studio chapter. The game then moves into the Color Walk, where five observed colors become a personal palette and lead into the first-mark painting activity.

## Technologies

- HTML5 and semantic browser controls
- Inline CSS3 and vanilla JavaScript
- Canvas and SVG drawing interactions
- Web Audio API procedural sound
- Local variable WOFF2 builds of Caveat and Fredoka

## Built with Codex and GPT-5.6

Codex with GPT-5.6 was used as an implementation and debugging collaborator during OpenAI Build Week. It helped decompose the experience into testable stateful interactions, extend the large standalone HTML game without breaking progression, implement and refine drag, drawing, audio, journal, accessibility, and Color Walk systems, and visually QA complete play paths.

GPT-5.6's long-context reasoning was especially useful for tracking coupled state across the game's many rituals while preserving narrative, interaction, accessibility, and visual requirements together. The human creative and product decisions remained central: Joyce defined the story, emotional tone, hand-painted direction, no-failure philosophy, ritual mechanics, Energy/Spark system, and intended audience.

Primary Codex Session ID (`/feedback`): `019f64fc-331e-7072-aeff-eba3fe2170bb`. This is the primary Lost Spark build thread; Codex records the same value as its `session_id`.

## Hackathon status

This folder is the clean, self-contained hackathon judging build. It preserves the complete playable web flow and has no runtime network dependencies. The separate Unreal prototype, development screenshots, source-art sheets, and QA artifacts are intentionally excluded from this lightweight deployment repository.
