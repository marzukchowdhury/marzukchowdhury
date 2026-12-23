[![Marzuk Haider Chowdhury · Applied AI Engineer in Coquitlam, BC](assets/aurora.svg)](https://marzuk-portfolio.vercel.app/engineering)

<p align="center">
  <a href="https://marzuk-portfolio.vercel.app/engineering"><strong>Engineering portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://marzuk-portfolio.vercel.app/Marzuk-Haider-Chowdhury-AI-Engineer-Resume.pdf">Résumé</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/marzuk-chowdhury-741a951b7/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:marzukchowdhury23@gmail.com">Email</a>
</p>

I’m Marzuk, an applied AI engineer. I built and run **[WriteHumanly](https://www.write-humanly.com/)**, an AI humanizer with **120+ paying customers**, and **[Pyxi](https://www.heypyxi.com/)**, an AI assistant for Windows that sees your screen, talks you through tasks and works across apps with your permission.

[![WriteHumanly · AI humanizer · 120+ paying customers. “We carried out repairs on 73 bicycles” becomes “We fixed 73 bikes.”](assets/writehumanly.svg)](https://marzuk-portfolio.vercel.app/engineering#write)

**WriteHumanly rewrites AI-generated drafts to sound natural in your own voice.** It aims to reduce the chance of being flagged by AI detectors while preserving your meaning, facts, citations and tone.

I built WriteHumanly solo, from the editor and Stripe subscriptions to the TypeScript checks that guard each rewrite. “Carried out repairs on” can become “fixed.” The 73 bikes have to stay 73.

[Try the editing demo](https://marzuk-portfolio.vercel.app/engineering#write) · [Read the AI code](https://github.com/marzukchowdhury/writehumanly-ai) · [Inspect the fact checks](https://github.com/marzukchowdhury/writehumanly-ai/blob/main/lib/fact-integrity.ts)

<details>
<summary><strong>Inside WriteHumanly</strong> · Why I stopped trusting my own scorer</summary>

When I asked my local scorer and an external detector to choose between two drafts, they agreed only **47–61%** of the time. Calling the detector for every draft was expensive. It accounted for **94–97%** of serving cost.

I now use the local scorer to narrow the field, then ask the detector which sentences need attention. If a targeted edit breaks a fact check or fails to improve the score, the previous version wins.

In a separate experiment, I fine-tuned Qwen3-4B with QLoRA on one 8 GB GPU. An LLM judge found that only **4 of 24** rewrites preserved the original meaning. A minimal edit pass brought that to **22 of 24** on the same six essays.

[![Meaning preserved in a separate experiment. Before repair, 4 of 24 rewrites. After repair, 22 of 24.](assets/meaning.svg)](https://github.com/marzukchowdhury/writehumanly-ai/blob/main/docs/fine-tuning.md)

[Decision log](https://github.com/marzukchowdhury/writehumanly-ai/blob/main/docs/decisions.md) · [Repair loop in TypeScript](https://github.com/marzukchowdhury/writehumanly-ai/blob/main/lib/humanize/v10-closed-loop.ts) · [Training notes](https://github.com/marzukchowdhury/writehumanly-ai/blob/main/docs/fine-tuning.md)

</details>

[![Pyxi · AI assistant for Windows. Hold Ctrl and Alt and ask Pyxi to turn a spreadsheet into a report.](assets/pyxi.svg)](https://marzuk-portfolio.vercel.app/engineering#pyxi)

**Hold <kbd>Ctrl</kbd> + <kbd>Alt</kbd> and tell Pyxi what you want done.** Ask it to total a budget in Google Sheets and draft a report in Google Docs, or play a song without leaving your work. If you’d rather do a task yourself, the firefly beside your cursor points to each control as Pyxi talks you through it.

[Try the desktop demos](https://marzuk-portfolio.vercel.app/engineering#pyxi) · [Get Pyxi for Windows](https://www.heypyxi.com/) · [Explore the source](https://github.com/marzukchowdhury/Pyxi)

<details>
<summary><strong>Inside Pyxi</strong> · How it points, draws and hands back control</summary>

**Pointing.** I pair a screenshot with the Windows UI Automation tree. The model picks a numbered control and Pyxi uses its actual screen bounds. A marker like `[point:12]` tells the overlay when to draw the arrow as Pyxi speaks.

[![An illustrative speech cue points to the Export button using control ID 12.](assets/pointing.svg)](https://github.com/marzukchowdhury/Pyxi#architecture)

**Drawing.** The model describes shapes, connections and narrated steps in a typed scene. My React Three Fiber renderer decides where the parts go and how they move. A follow-up like “show me the inside” edits the same scene.

[![Pyxi explains how a processor works by separating its layers in 3D.](assets/processor.svg)](https://marzuk-portfolio.vercel.app/engineering#pyxi)

**Control.** Pyxi asks before using the mouse or keyboard. Moving the mouse or pressing <kbd>Esc</kbd> interrupts it. Browser jobs run through [Otto](https://github.com/marzukchowdhury/otto), which records each step so Pyxi can replay the job as a walkthrough.

[Architecture](https://github.com/marzukchowdhury/Pyxi#architecture) · [Windows controls](https://github.com/marzukchowdhury/Pyxi/blob/main/src/pyxi/screen/uia.py) · [3D scene schema](https://github.com/marzukchowdhury/Pyxi/blob/main/src/pyxi/scenes/spec.py)

</details>

## In development

**[Otto](https://github.com/marzukchowdhury/otto)** · My browser agent uses LangGraph and Playwright to plan, act and verify each step. [Compare four models on seven tasks](https://marzuk-portfolio.vercel.app/engineering#otto).

**[SolomindLM](https://github.com/samintisar/SolomindLM)** · I worked with [Samin Tisar](https://github.com/samintisar) on source ingestion, prompts and research chat. [Trace an answer to its sources](https://marzuk-portfolio.vercel.app/engineering#solomindlm).

**[RaidWorthy](https://marzuk-portfolio.vercel.app/engineering#raidworthy)** · I built a local video pipeline that finds highlights in hours of footage, follows the speaker and reframes clips for vertical video. The code is private.

---

I spent **8+ years in [accounting](https://marzuk-portfolio.vercel.app/)** and led a team that processed nearly 4,000 invoices a month. That’s where I learned to follow a number back to its source. It’s also why I care about those 73 bikes.

**Open to applied AI engineering roles in Canada.** [Get in touch →](mailto:marzukchowdhury23@gmail.com)
