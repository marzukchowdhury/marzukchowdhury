# Hi, I'm Marzuk 👋

Applied AI engineer in Coquitlam, BC, Canada. I build LLM products where the model proposes and deterministic code decides.

Before engineering, I spent 8+ years running finance operations, leading a team that processed close to 4,000 invoices a month. That background shapes how I build: accuracy first, every number traceable.

## Featured project: WriteHumanly

**[write-humanly.com](https://www.write-humanly.com)** is a live, paid SaaS I built alone in 2026. It rewrites AI-generated drafts so they read naturally, without changing the facts.

The AI part of the system is public here: **[writehumanly-ai](https://github.com/marzukchowdhury/writehumanly-ai)**

- **Fact-integrity gate:** deterministic checks reject any output that changes numbers, dates, names or amounts.
- **Verify-and-repair loop:** generate candidates across several models, score them, repair only the flagged sentences, and fall back to a verified result on any failure.
- **Evaluation first:** found the in-house scorer agreed with ground truth only 47-61% of the time, then moved release decisions to ground-truth evals backed by 290+ tests.
- **Fine-tuning:** QLoRA on Qwen3-4B-Base on a single 8 GB GPU cut the detector AI-score from 65.6% to 20.6% (11.1% with best-of-4 sampling).
- **Cost:** found one vendor was 94-97% of serving cost and restructured the pipeline around a single verification call.

## AI agents

**[Otto](https://github.com/marzukchowdhury/otto)** is an open-source browser agent. Give it a goal and it plans, opens a real browser, navigates, reads and fills forms, narrating every step.

- LangGraph state machine (plan, observe, decide, act, replan) driving Playwright
- Guardrails enforced in code: domain allowlists at the network layer, no typing into password or card fields, approval before submit, send or pay
- Hard budgets on steps, tokens, dollars and time, with replayable trajectories and screenshots for every step
- Eval suite of 7 deterministic tasks, including a prompt-injection trap, that tracks false-success rate; 39 offline tests

**[Pyxi](https://github.com/marzukchowdhury/Pyxi)** ([heypyxi.com](https://heypyxi.com)) is a little firefly on your desktop that sees your screen, talks with you, points at things, does the clicking when you let it, and explains in 3D. Browser work is handed to Otto.

- Electron overlay with a React Three Fiber 3D layer; the model writes a typed scene spec, never code
- Drives your real mouse and keyboard only after you press Allow; bookings stop before payment and never pay
- Named agent teammates with handoffs (Scout, Quill, Sketch), Ghost Walkthroughs that replay any browser job as a tutorial, and an opt-in Memory Palace
- 105 offline backend tests and 20 renderer tests; one-click Windows installer with a free beta that needs no API key

## More AI projects

**[SolomindLM](https://github.com/samintisar/SolomindLM)** ([solomindlm.com](https://www.solomindlm.com)) is an open-source AI research platform I work on with [Samin Tisar](https://github.com/samintisar). Collect sources, chat with them with citations, and turn them into reports, study material and audio.

- Wrote the prompts behind the Studio features: reports, flashcards, quizzes, mind maps, infographics and podcast-style audio overviews
- Tuned the LLM outputs and the generation pipeline for structure and quality
- Worked on source ingestion for PDFs, images, audio and web pages, so uploaded material becomes content the AI can search and cite
- Worked on the RAG chat: streaming answers with citations, @mentions of specific sources, multi-step deep research and literature reviews

**RaidWorthy Clip Engine** (private repository) is a local AI video pipeline for RaidWorthy, a streamer-clipping brand I co-run. It turns a 4 to 5 hour stream into ranked, ready-to-post vertical Shorts.

- Scores moments from loudness, reaction words, speech rate and chat-replay spikes, then Gemini picks the winners and writes hooks
- AI reframing detects the facecam for a split layout and, on IRL streams, learns the streamer's face and follows it with smooth pans
- Word-by-word animated captions, an AI narrator, dubbing into 10 languages, and a Gemini safety check on every clip before approval
- Runs entirely on a local GPU with Python, FFmpeg and faster-whisper, plus a browser-based studio to review, edit and approve

## Tools I use

TypeScript · Node.js · Python · Next.js · Playwright · LangGraph · Electron · Convex · Stripe · RAG · FFmpeg · faster-whisper · REST APIs and webhooks · Vitest · PyTorch · Hugging Face (PEFT, TRL) · OpenAI, Gemini and open models · Claude Code daily

## Get in touch

- Email: marzukchowdhury23@gmail.com
- LinkedIn: [marzuk-chowdhury-741a951b7](https://www.linkedin.com/in/marzuk-chowdhury-741a951b7)
- Open to applied AI, technical support and finance-systems roles in Canada (open work permit, no sponsorship needed)
