<div align="center">

🌐 [简体中文](./README.md) · **English**

# Anti-Slop Design

### Design that doesn't look like an AI made it.
**让 AI 的设计产出，不再像 AI 做的。**

**Agent Skill** &nbsp;·&nbsp; **3 Stages** &nbsp;·&nbsp; **7 Techniques** &nbsp;·&nbsp; **Prompt Library**

[![Agent Skill](https://img.shields.io/badge/agent-skill-4A7C59?style=flat-square)](./SKILL.md)
[![3 Stages](https://img.shields.io/badge/process-3%20stages-9B3B48?style=flat-square)](#method)
[![7 Techniques](https://img.shields.io/badge/techniques-7-D96B43?style=flat-square)](#method)
[![Prompt Library](https://img.shields.io/badge/prompts-EN%20%2B%20ZH-4285F4?style=flat-square)](./references/prompt-library.md)
[![MIT](https://img.shields.io/badge/license-MIT-6E6A63?style=flat-square)](./LICENSE)

**The problem is not that the model is weak. It is that every step picks the token most likely to please everyone.**<br>
The result is design-by-committee: purple gradients, text-left/image-right, glowing cards — safe, correct, forgettable.

This skill does one thing: **push the model off its most predictable choice.**<br>
With true random seeds, tasteful ambition prompts, a screenshot-only critic, real generated imagery, and one ruthless subtraction pass at the end.

[**⚡ Install in 30 seconds →**](#install) &nbsp;·&nbsp; [Method](#method) &nbsp;·&nbsp; [Slop checklist](#checklist) &nbsp;·&nbsp; [What this adds](#differences)

<sub>Distilled from Anshu Chimala's "How to turn your AI into a world-class designer" · not a translation, not a reprint</sub>

</div>

---

> **中文** — 一个给智能体用的设计 skill：把 AI 生成的设计推离模板默认解。三阶段七技法（随机种子、野心提示、只看截图的批评家子代理、生成图像、做减法、压实留白），附中英双语提示词库。提炼自 Anshu Chimala 在 Lenny's Newsletter 的文章，不是翻译或转载。

<a id="why"></a>

## 😮‍💨 Why it exists

An LLM is a next-token predictor. In a design task it keeps picking **the token most likely to please everyone**, producing the greatest common denominator of a design committee. Good design starts from **feeling** and creates memory by breaking rules — the two are naturally opposed.

| What people usually do | What this skill does |
| --- | --- |
| Prompt "modern, minimal, premium" → the same template face every AI produces. | **Start from a concrete inspiration source** (a game, an interior-design trend, an art installation), then let the model execute. |
| Ask the model to "think of a random design" → it emits something that sounds random but is fixed. | **Inject randomness from outside the model**: generate a seed string with a script, then let the model find sub-patterns in it. |
| Let the agent review its own work → it sees the code, decisions and rationale, so it cannot step back. | **A critic in a fresh context**: screenshot only, no code, no iteration history. |
| Only add: gradients, glows, labels and containers pile up. | **End with subtraction**: remove elements that add no value, then tighten excess whitespace. |

> In one line: **good design is not "more decoration", it is "less like the default answer."**

---

<a id="method"></a>

## 🧭 Three stages, seven techniques

| Stage | Goal | Techniques | Cost |
| --- | --- | --- | --- |
| **Discover** | Escape the average solution; get an ambitious brief | **T1 Seed string**, **T2 Ambition prompt** | Free |
| **Define** | Inject individual character | **T3 Critic subagent**, **T4 Image generation**, **T5 Video generation** | T3 low; T4 / T5 **paid** |
| **Deliver** | Sand off rough edges | **T6 Subtraction**, **T6+ Whitespace compaction** | Free |

### Stage 1 · Discover: widen the space first

- **T1 Seed string (free, 30 seconds)**: generate a truly random string with `openssl rand -hex 24`, then ask the model to find sub-patterns, special numbers and emergent structure in it as a creative direction. **The string is inspiration only; never show it in the design.** The point is to keep the model from inventing its own "random" number.
- **T2 Ambition prompt (free, highest leverage)**: bring a concrete inspiration source into the prompt instead of writing "modern and minimal." The original's three examples: a pixel-art landing page where each screen is a game still; an isometric 3D city where features become neighborhoods; a radically asymmetric layout with dissonant colors.
  When you cannot find inspiration, use the three-step method: have the AI list many ideas with deliberately little detail → **you pick one and state what you actually like and hate** → have it write a POC prompt an agent can execute. **Step two cannot be outsourced**, or you get the average again.

### Stage 2 · Define: give the design a personality

- **T3 Critic subagent (low cost, strongest effect)**: screenshot in a browser → start a subagent in a fresh context with only the screenshot path and the critic prompt → feed the critique back to the implementer → screenshot again and re-score. **Stop when 1–2 consecutive rounds reach 9/10.**
  Four rules: don't ask subjective questions like "is it beautiful"; give reference images but say "baseline, not to copy"; **never put the 9/10 threshold in the critic prompt**; use the same critic prompt every round or the baseline drifts.
- **T4 Image generation (paid)**: coding agents reach for gradients, shapes and basic patterns because they are easy to write — exactly the biggest tell of AI design. Feed in real images / 3D / shaders, and verify frame by frame in the browser after landing.
- **T5 Video generation (paid, optional)**: (1) render a loop over a solid background, matte it, and overlay it anywhere in the UI; (2) use keyframe interpolation for fluid state transitions, **seeding each clip with the last frame of the previous one**, scrubbed on scroll.

> 💰 **Hard cost gate**: before T4 / T5, produce a quote (image count / resolution / estimated cost) and **execute only after confirmation**. Never raise specs or regenerate on your own.

### Stage 3 · Deliver: subtract

- **T6 Remove what adds no value (free, most often skipped)**: delete gradients, glows, redundant containers and labels the imagery already communicates; replace custom components that look worse than native ones. The original author says that when polishing AI design, **most of the effort goes into deleting things** — models avoid risk, and "delete code" is risky, so you must push.
- **T6+ Compact whitespace (measured addition)**: models equate generous spacing with premium. On narrow media — phone long-images, chat cards, vertical posters — excess whitespace just makes people scroll several screens. Measured on the same 1,819-character content, **tightening spacing only, without changing type size or a single word**, cut a long image from 14,901px to 13,230px (−11%) and visibly raised information density.

---

<a id="install"></a>

## ⚡ Install in 30 seconds

This is a **skill an agent reads**, not a runnable app:

```bash
git clone https://github.com/Melinda-Mel/anti-slop-design.git

# Option 1: drop the folder into your skills directory (WorkBuddy / Claude Code, etc.)
cp -r anti-slop-design ~/.workbuddy/skills/

# Option 2: load SKILL.md as a system prompt or project rule
# Read references/ on demand instead of stuffing everything into context
```

> The skill body (`SKILL.md`) is written in Chinese. The prompt library keeps **the original English prompts** plus Chinese variants, so an English-speaking agent can still copy the templates directly.

The smallest useful loop is three steps:

```text
1. Generate a seed        openssl rand -hex 24
2. Write an ambition prompt   inspiration source + what you like/hate (template: references/prompt-library.md → T2)
3. Subtract after building    one T6 pass, then one T6+ pass on whitespace
```

> Zero budget or quick validation: **T1 + T2 + T6** are the best value in the set and alone will beat most AI output.
> Budget for production: add T3, then T4. Use T5 only when motion itself is the selling point.

### When to use it — and when not to

**Use**: landing pages, app UI, product sites, campaign pages, dashboards — any "must look good and be recognizable" generation task.

**Don't use**: admin back offices, forms, utility interfaces (predictability is a feature there); projects with a strict brand system; a micro-change such as one button color.

---

<a id="checklist"></a>

## ✅ The slop checklist

Run through it before delivery. Any hit means go back:

- [ ] Purple / blue-violet gradients (the most frequent AI default)
- [ ] Text-left/image-right + top nav + one CTA below (the universal skeleton)
- [ ] Glow effects, gradients pretending to be real material
- [ ] Copy that over-explains, or elements with no actual use
- [ ] Custom buttons / inputs that look worse than native platform components
- [ ] Piles of decorative emoji
- [ ] "Safe" metaphors: terracotta pots, coffee cups, handshakes
- [ ] **Excess whitespace**: gaps around sections larger than the content, line height so loose it reads as empty, low information density
- [ ] **Re-run with a different model and get almost the same result** → you haven't escaped slop yet

### Six common traps

1. Skipping Discover and asking the AI to build immediately → guaranteed default answer.
2. Letting the critic see the code → objectivity gone. Screenshot only.
3. No stop condition → infinite paid iterations.
4. Using AI-generated inspiration directly → still the average; the human must steer.
5. Only adding, never subtracting → 90% of the "AI feel" is redundancy, not lack of decoration.
6. Throwing away failed prompts → keep them in the "revival zone" of `references/prompt-library.md` and retry with the next model.

---

<a id="differences"></a>

## 🔍 What this repo adds

**This is a distillation, not a translation or reprint.** The method and all original insight belong to the original author. This repo adds four things on top, each usable on its own:

1. **Concrete T3 operation inside agent tools**: screenshot → fresh-context critic → feed back → re-screenshot and re-score, including stop conditions and the "do not put 9/10 in the critic prompt" guardrail.
2. **A cost gate for T4 / T5**: quote image count / resolution / estimated spend before execution; no silent spec increases or regeneration.
3. **T6+ whitespace compaction (measured 2026-09-20)**: measure height before/after as an objective metric, use a replace script that asserts "exactly one hit per rule," back up first, inspect the first two screens after; measured −11% long-image height.
4. **A checkable slop checklist and six traps** to run before delivery.

> ⚠️ Effectiveness depends on your agent having browser screenshots, subagents and image generation. Without them, T1 / T2 / T6 still work.

---

## 📁 Repository layout

```text
.
├── README.md                        # Chinese edition (this file's twin)
├── README.en.md                     # This English edition
├── SKILL.md                         # Main file: 3-stage process + 7 techniques + checklist + traps
├── references/
│   ├── prompt-library.md            # Full prompts (original English + Chinese variants) + revival zone
│   └── applying-to-existing-html.md # Pipeline for rebuilding an existing HTML report into multiple layouts
└── LICENSE                          # MIT
```

---

## 🙏 Source & credit

| Item | Detail |
| --- | --- |
| Original | **How to turn your AI into a world-class designer** |
| Author | **Anshu Chimala** (former Apple software engineering & design lead, 12 years) |
| Publisher | Lenny's Newsletter guest essay, 2026-09-01 |
| Link | <https://www.lennysnewsletter.com/p/how-to-turn-your-ai-into-a-world> |

The method and all original insight belong to **Anshu Chimala** and **Lenny's Newsletter**. This repo is a distillation plus workflow operationalization and is not affiliated with the author; if the author or publisher objects, contact the maintainer and it will be removed.

## 📄 License

[MIT](./LICENSE). The original article's content remains copyright Anshu Chimala and Lenny's Newsletter.

<div align="center">
<sub>AI slop is not "not pretty enough" — it is "too close to the average."</sub>
<br><br>
<sub>Deleting takes more taste than adding.</sub>
</div>
