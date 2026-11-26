# DocuVoice 🎙️

> Turn any documentation into a multi-voice audio podcast.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=for-the-badge&logo=elevenlabs&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Online-22c55e?style=for-the-badge)](https://docu-voice-nine.vercel.app/)

Built with [Kiro](https://kiro.dev) spec-driven development + [ElevenLabs](https://elevenlabs.io) APIs for **ElevenHacks #5**.

## Demo

[🚀 Live Demo](https://docu-voice-nine.vercel.app/)

## What it does

Paste any GitHub README URL and DocuVoice generates a navigable audio podcast with different voices per section type.

## Tech Stack

- Next.js 16 + React 19 + TypeScript 5
- Tailwind CSS 4
- ElevenLabs TTS, Sound Effects & Music APIs
- FFmpeg for audio assembly
- Vercel for deployment

## Run locally

```bash
cd docuvoice
npm install
echo "ELEVENLABS_API_KEY=your_key" > .env.local
npm run dev
```

## Agensi Skill

The same narration flow is packaged for the [Agensi](https://www.agensi.io/skills/docuvoice-readme-to-podcast) marketplace in [`agensi-skill/`](agensi-skill/).

It consists of instructions plus a zero-dependency Node.js script.

When used through an Agensi-connected agent, it runs on Agensi's ElevenLabs tools (paid from your Agensi balance — no ElevenLabs API key required). Your own `ELEVENLABS_API_KEY` is also supported as an alternative.

The Next.js app in `docuvoice/` remains unchanged.

## Built with Kiro Spec-Driven Development

Requirements, design, and tasks were defined as specifications first, then implemented by Kiro's AI agent.

See `.kiro/specs/` for the full specifications.

---

*#ElevenHacks #CodeWithKiro*
