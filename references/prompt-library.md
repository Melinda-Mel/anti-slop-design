# 提示词库 · 反 AI 味设计

英文原版来自 Anshu Chimala 的原文（对编码智能体英文通常更好使）。
中文变体给需要中文沟通的场景。**带 `[ ]` 的是要你填的空。**

---

## T1 · 种子串注入多样性

**英文原版（照抄）**
```
I want you to build me a landing page for [我的产品].

Follow this procedure:

1. Generate a long, random alphanumeric string using a shell script.
2. Define the creative direction (color scheme, layout, typography, etc.) based on the string. Look beyond the surface for subpatterns, special numbers, anything that inspires you.
3. Use your judgment to bring this direction to life and make it look great.

Don't reveal the string in the design. It's only for your inspiration.
```

**中文变体**
```
帮我给 [我的产品] 做一个落地页。按下面的步骤来：

1. 用 shell 脚本生成一长串随机字母数字字符串。
2. 基于这串字符定义创意方向（配色、布局、字体等）。不要只看表面，去找里面的子模式、特殊数字、任何能启发你的东西。
3. 用你的判断把这个方向做出来，并且要做得好看。

不要把那串字符暴露在设计里。它只是你的灵感来源。
```

**本地生成种子串**（macOS）
```bash
openssl rand -hex 24
```
> 必须用脚本生成。让模型"想一个随机字符串"无效——它想出来的不随机。

---

## T2 · 野心提示 + 三步找灵感法

### 2a. 野心提示示例（原文三例，照抄）
```
Build me a landing page for my productivity app, with a bold pixel art theme and stunning
graphics. Each section should feel like a still from a video game, yet somehow it should
all function as a landing page.
```
```
Build me a landing page for my productivity app, set in an isometric living 3D city, where
different features are somehow represented by neighborhoods or buildings.
```
```
Build me a landing page for my productivity app, with a radically asymmetric layout,
dissonant colors and typography, and uncomfortable negative space. Break all the rules
but still make it look good.
```

### 2b. 三步找灵感法

**Step 1 — 大量列想法，故意不给细节**
```
I want to come up with a bold, unique design language for my product. Can you list as many
ideas as you can, with short, high-level descriptions? Go broad, not deep.
```

**Step 2 — 你挑喜欢的，说出真实反应，让它打磨**（原文示例，注意这里有"我"的品味）
```
Industrial Control Panel:

- I'm imagining something tactile. Clicky, satisfying buttons, nice sounds.
- Initially I pictured something cartoony or skeuomorphic, but this feels tacky to me. Avoid that.
- Instead, want consistent components and little touches that land this look without going overboard.
- Gray gradients would look boring. Need more texture. Maybe we can incorporate some color, while retaining the control panel feel?

Can you sharpen this one based on my tastes?
```

**Step 3 — 写成可直接执行的 POC 提示词**
```
Can you write a concise prompt that an AI agent could use to build an initial POC page with this?
```

> ⚠️ Step 2 是全套里最不能外包的一步。跳过它 = 拿到平均值。
> 必须你来说"我喜欢什么 / 我觉得哪里俗气 / 我想要什么不要什么"。

---

## T3 · 批评家子代理迭代循环

### 3a. 给实现方的提示词（原文照抄）
```
I want you to improve this design. To figure out what to focus on, use a [强模型] subagent
as a design critic.

Follow this procedure at each iteration:

- Capture a screenshot of the current design
- Invoke the critic in a fresh context, with just the screenshot, not the code,
  implementation details, or earlier iterations/critiques
- Ask it to evaluate the aesthetic that the design is going for, imagine how a top design
  studio would execute this aesthetic, then outline the biggest gaps
- Lastly, it should provide a score out of 10 indicating how close the current design is
  to that studio-level quality bar

Provide this guidance to the critic in its prompt:

- It should think high-level about the overall structure and composition as well as look at the fine details
- It should watch out for patterns that feel overdone, excessive, or otherwise obviously AI-generated, and penalize them
- It should provide tight, specific feedback, not vague prose
- It should be bold and opinionated, not rely on what's safe or easy

Your work is only complete when the critic independently deems it 9/10 or higher. Do not put
that criterion in the critic prompt; keep it objective in its scoring. Use the same critic
prompt each time.
```

### 3b. 批评家自身的提示词（由实现方调用时传递，原文要点重组）
```
You are a design critic at a top design studio. You are reviewing a screenshot of a work-in-progress design.

You have NOT seen the code, the implementation, or any previous iterations. Judge only what you see.

1. Identify the aesthetic this design is going for.
2. Imagine how a top design studio would execute that same aesthetic.
3. Outline the biggest gaps between the two. Be specific and tight — no vague prose.
4. Consider both high-level structure/composition AND fine details.
5. Penalize anything that feels overdone, excessive, or obviously AI-generated.
6. Be bold and opinionated. Do not default to what is safe or easy.
7. Output a score out of 10 for how close this is to studio-level quality.

Reference images attached are a BASELINE and MOODBOARD for quality — not a target to copy.
```

### 3c. 客观基线的三种写法（原文分级，按这个顺序升级）
```
差:  Judge if our design looks beautiful, not AI-generated.
还行: Review the aesthetic we're going for, visualize how a top design studio would execute
     it, then judge our design's quality against that bar.
好:  Here are 5 designs: 4 professional examples and 1 screenshot of our product.
     Rank them by polish and taste level.
```

### 3d. WorkBuddy 落地要点
- 截图：用 `agent-browser` 技能截图 → 存绝对路径 → **只把路径**给批评家子代理。
- 批评家：`Agent` 工具新起，模型选 `reasoning`；实现方可选 `default`/`lite`。
- 停止：先跑 1–2 轮看是否收敛，收敛就继续到 9/10，不收敛就砍掉这个方向换一个。
- 门槛 9/10 **只写在实现方的提示词里**，绝不写进批评家提示词。

---

## T4 · 图片生成增强（💰 花钱，先报价）

```
The design is pretty plain. Add more personality using image generation. Consider shaders or
3D effects in combination with images to create more interesting visuals.

For image generation, use this OpenAI API key (only use it locally, do not store it in the
code or product): [KEY]

Verify that your work looks right frame-by-frame in the browser.
```

**原文给的三条接入路径**（按你的工具链选）：
- 用 Codex / Antigravity / Grok Build → 直接说"用你内置的图片生成"。智能体会，但你不说它不做。
- 用 Claude Code 但有 ChatGPT 订阅 → "用 Codex CLI 生成图片，没有就帮我装，走我的订阅额度不要走 API key。"
- 只有 Claude 或其他工具 → 给 OpenAI / Gemini API key。**单独开一个、设紧限额**，方便随时吊销。

**Key 安全写法**（原文建议，照抄）
```
Create a gitignored file called .env.agents, store this API key in it, and note to yourself
in AGENTS.md/CLAUDE.md that these keys are for you to use during development (but must not
ship with the product).
```

---

## T5 · 视频生成（💰 花钱，可选）

### 5a. 会动的图形（抠像叠加）
```
Can you replace the image on this page with a looping video clip that does something more
interesting? [描述你想要的运动，例如：让水晶碎裂开来并缓慢旋转].

To get convincing glass refraction effects, render the video of the glass over the page
background colors first (so it bakes in the refraction effects), then remove the background
with a video matting model.

Use this fal.ai API key: [KEY]

Find appropriate recent models for video generation and background removal.
```
> 关键技巧：先用纯色/页面背景色渲染，把折射烘进去，再用抠图模型去背景。这样叠在 UI 上看不出是视频。

### 5b. 状态之间的流体转场（关键帧插值）
```
Build a demo page for [产品] that uses a video model to create interactive transitions
between a couple of screens. Each screen should show [产品] in a different state, with
vertical motion that feels appropriate for scrolling:

- Initially, [状态 A]
- Then [状态 B]
- Finally, [状态 C]

Generate the initial frame using your image generation skill. Then, generate a video clip
that starts from that frame and animates to the next state. Use the final frame of that
video to seed the next transition so that it continues seamlessly. Scrub through the
transitions one by one as the user scrolls.

Use this fal.ai API key: [KEY]

Use a video model with strong physics and consistency, like [模型名].
```
> 关键技巧：**用上一段的最后一帧去 seed 下一段**，这样多段转场能无缝衔接。

---

## T6 · 做减法（免费，最后必做）

**原文作者实际用的三条指令**（照抄）
```
- Simplify the layout into an image-centric grid
- Get rid of gradients, glows, and unnecessary containers
- Aim for a truly minimalist aesthetic that feels Apple-native
```

**通用版**
```
Go through this design and remove everything that doesn't add value. Specifically:

- Remove gradients, glow effects, and decorative containers
- Remove redundant labels where the visuals already communicate the point
- Replace custom buttons/inputs with native platform components if the native ones look better
- Tighten the text: smaller, simpler, less of it

Be aggressive. Deleting is safer than adding here. Show me what you removed and why.
```

**自问清单**（改完过一遍）
- 这个元素去掉，用户会损失什么？答不上来 → 删。
- 这个标签，图片是不是已经说清楚了？是 → 删。
- 这个自定义组件，比原生的好看吗？不是 → 换回原生。

---

## 待复活区（失败提示词存档）

跑砸了的提示词**别删**，存在这里，等新模型出来再跑一遍。
格式：`日期 | 用了什么模型 | 提示词（或指向文件） | 为什么失败`

| 日期 | 模型 | 提示词摘要 | 失败原因 |
|---|---|---|---|
| _（空，等你填）_ | | | |
