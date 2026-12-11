<div align="center">

🌐 **简体中文** · [English](./README.en.md)

# 反 AI 味设计 · Anti-Slop Design

### 让 AI 的设计产出，不再像 AI 做的。
**Design that doesn't look like an AI made it.**

**Agent Skill** &nbsp;·&nbsp; **3 阶段 · 3 Stages** &nbsp;·&nbsp; **7 技法 · 7 Techniques** &nbsp;·&nbsp; **完整提示词库 · Prompt Library**

[![Agent Skill](https://img.shields.io/badge/agent-skill-4A7C59?style=flat-square)](./SKILL.md)
[![3 Stages](https://img.shields.io/badge/process-3%20stages-9B3B48?style=flat-square)](#method)
[![7 Techniques](https://img.shields.io/badge/techniques-7-D96B43?style=flat-square)](#method)
[![Prompt Library](https://img.shields.io/badge/prompts-EN%20%2B%20ZH-4285F4?style=flat-square)](./references/prompt-library.md)
[![MIT](https://img.shields.io/badge/license-MIT-6E6A63?style=flat-square)](./LICENSE)

**问题不在模型不够强，而在它每一步都选「最可能取悦所有人」的 token。**<br>
结果就是设计委员会式的最大公约数：紫色渐变、左文右图、发光卡片——安全、正确、平庸。

这个 skill 只做一件事：**把模型从「最可预测的选择」上推开。**<br>
用真随机种子、带品味的野心提示、只看截图的批评家、真实的图像素材，以及最后那次狠心的减法。

[**⚡ 30 秒装好 →**](#install) &nbsp;·&nbsp; [三阶段七技法](#method) &nbsp;·&nbsp; [AI 味自检清单](#checklist) &nbsp;·&nbsp; [和原文的差异](#differences)

<sub>提炼自 Anshu Chimala《How to turn your AI into a world-class designer》· 不是翻译，不是转载</sub>

</div>

---

> **EN** — A skill for agent tools that pushes AI-generated design away from template defaults: a three-stage, seven-technique process (random seeds, ambition prompts, a screenshot-only critic subagent, generated imagery, subtraction, whitespace compaction) with a bilingual prompt library. Distilled from Anshu Chimala's essay in Lenny's Newsletter, not a translation or reprint.

<a id="why"></a>

## 😮‍💨 为什么需要它？ / Why

LLM 是 next-token 预测器。做设计时，它每一步都挑**最可能取悦所有人**的那个 token，于是产出一个「设计委员会」式的最大公约数。而好设计起始于**感受**，靠打破规则制造记忆点——两者天然相反。

| 常见做法 | 这个 skill 的做法 |
| --- | --- |
| 提示词写「现代简约、高级感」→ 得到所有 AI 都长得一样的模板脸。 | **先给一个具体的灵感源**（一款游戏、一种室内潮流、一个艺术装置），再让模型执行。 |
| 让模型「想一个随机设计」→ 它吐出听起来随机、实际固定的配色与结构。 | **从模型外部注入真随机**：脚本生成种子串，再让模型从中找子模式。 |
| 自己评审自己的产出 → 它看得见代码、决策和理由，无法退一步看全局。 | **全新上下文的批评家**：只看截图，不看代码，不给迭代历史。 |
| 只加不减：渐变、发光、标签、容器越堆越多。 | **最后一步是减法**：删掉不产生价值的元素，再压掉过量留白。 |

> 一句话原理：**好设计不是「更花哨」，而是「更不像默认解」。**

---

<a id="method"></a>

## 🧭 三阶段 · 七技法 / Three stages, seven techniques

| 阶段 | 目标 | 技法 | 成本 |
| --- | --- | --- | --- |
| **Discover** 探索 | 跳出平均解，拿到有野心的设计简报 | **T1 种子串**、**T2 野心提示** | 免费 |
| **Define** 深化 | 给设计注入个体性格 | **T3 批评家子代理**、**T4 图片生成**、**T5 视频生成** | T3 低；T4 / T5 **花钱** |
| **Deliver** 交付 | 磨掉粗糙边缘，收干净 | **T6 做减法**、**T6+ 压实留白** | 免费 |

### Stage 1 · Discover：先把空间摊开

- **T1 种子串注入多样性（免费，30 秒）**：用 `openssl rand -hex 24` 生成真随机串，让模型从字符里找子模式、特殊数字和涌现的结构，作为创意方向。**串只做灵感，不出现在设计里**；关键是别让模型自己编随机数。
- **T2 野心提示（免费，最高杠杆）**：把一个具体的灵感源带进提示词，而不是写「现代简约」。原文三例：像素艺术每一屏像游戏静帧、等距 3D 城市把功能变成街区、彻底不对称的布局与不和谐配色。
  找不到灵感时用三步法：让 AI 大量列想法（故意不给细节）→ **你来挑，并说出真实好恶** → 让 AI 写成可直接执行的 POC 提示词。**第二步不能外包**，否则拿到的还是平均值。

### Stage 2 · Define：给设计装上性格

- **T3 批评家子代理（低成本，效果最猛）**：浏览器截图 → 起一个全新上下文的子代理，只给截图路径 + 批评家提示词 → 反馈回灌实现方 → 再截图重评。**停止条件：连续 1–2 轮到 9/10 就停。**
  四条铁律：别问「美不美」这种主观问题；给参考图但要说明「是基线，不是照抄」；**9/10 的门槛不要写进批评家提示词**；每轮用同一份提示词，否则基线漂移。
- **T4 用图片生成填血肉（💰 花钱）**：编码智能体爱用渐变、形状、基础图案这些代码里顺手的替代品，这正是 AI 味的最大破绽。喂真实图像 / 3D / 着色器，落地后必须在浏览器里逐帧验证。
- **T5 用视频生成做高级动效（💰 花钱，可选）**：① 纯色背景渲染循环短片，抠像后叠在 UI 上；② 用关键帧插值做状态间流体转场，**用上一段最后一帧 seed 下一段**，随滚动逐帧 scrub。

> 💰 **费用闸门（硬性）**：T4 / T5 动手前先出报价单（张数 / 分辨率 / 预计金额），**等确认后再执行**。不许擅自提规格或重复生成。

### Stage 3 · Deliver：做减法

- **T6 砍掉不产生价值的元素（免费，最容易被跳过）**：删渐变、发光、多余容器、图片已说清楚的标签，把难看的自定义组件换回原生。原文作者说，打磨 AI 设计时**大部分精力都花在删东西上**——模型不爱冒险，而「删代码」恰恰是冒险，所以这一步必须你推它。
- **T6+ 压实留白（作者实测补充）**：模型把「宽松」等同于「高级」，但在手机长图、微信、竖版卡片上，过量留白只会让人滚好几屏。实测同一篇 1819 字内容**只压间距、不动字号与文字**，长图 14901px → 13230px（约 −11%），信息密度明显提升。

---

<a id="install"></a>

## ⚡ 30 秒装好 / Quick start

这是一个**给智能体读的 skill**，不是可运行的应用：

```bash
git clone https://github.com/Melinda-Mel/anti-slop-design.git

# 方式一：整个文件夹放进 skills 目录（WorkBuddy / Claude Code 等）
cp -r anti-slop-design ~/.workbuddy/skills/

# 方式二：把 SKILL.md 作为系统提示或项目规则加载
# references/ 按需读取，不用一次性塞进上下文
```

装好之后，最小的可用循环只有三步：

```text
1. 生成种子串        openssl rand -hex 24
2. 写一个野心提示    把灵感源 + 你的好恶写进去（模板见 references/prompt-library.md → T2）
3. 做完就做减法      按 T6 删一轮，再按 T6+ 压一档留白
```

> 零预算或快速验证：**T1 + T2 + T6** 这三个是全套里性价比最高的，光靠它们就能甩开大多数 AI 生成物。
> 有预算、要出成品：加 T3，再上 T4。T5 只在「动态本身就是卖点」时用。

### 什么时候用 / 不用

**用**：落地页、App UI、产品官网、活动页、数据看板——任何「要好看且要有辨识度」的生成任务。

**不用**：后台管理系统、表单、工具类界面（这里可预测性是优点）；已有明确品牌规范要严格遵守的场景；只改一个按钮颜色的微改动。

---

<a id="checklist"></a>

## ✅ AI 味自检清单 / The slop checklist

交付前逐条过，中一条就回去改：

- [ ] 紫色 / 蓝紫渐变（最高频的 AI 默认解）
- [ ] 左文右图 + 顶部导航条 + 下面一个 CTA 按钮（万能骨架）
- [ ] glow / 发光效果、渐变背景冒充真实材质
- [ ] 文案过度解释，或元素没有任何实际用途
- [ ] 自定义按钮 / 输入框比平台原生组件还难看
- [ ] 装饰性 emoji 堆砌
- [ ] 陶罐、咖啡杯、握手这类「安全的」配图隐喻
- [ ] **留白超标**：段落 / 标题上下空隙比内容还显眼，行高松到一眼看出「虚」，信息密度低
- [ ] **换一个模型重跑，出来的东西跟你这个几乎一样** → 说明还没脱 slop

### 六条常见坑

1. 跳过 Discover 直接让 AI 做 → 必然拿到默认解。
2. 让批评家看代码 → 立刻失去客观性。只给截图。
3. 不设停止条件 → 无限迭代烧钱。
4. AI 给的灵感直接用 → 还是平均值，必须由使用者掌舵。
5. 只加不减 → 90% 的「AI 感」来自冗余，不是来自不够花哨。
6. 失败的提示词扔掉 → 存进 `references/prompt-library.md` 的「待复活区」，新模型出来再试。

---

<a id="differences"></a>

## 🔍 和原文的差异 / What this repo adds

**这是「提炼总结」，不是翻译或转载。** 方法论与全部原始洞察归原作者；本仓库在此之上补了四块，都可以单独拿走用：

1. **T3 在智能体工具里的具体操作**：截图 → 全新上下文批评家 → 回灌 → 再截图重评，含停止条件与「9/10 门槛不要写进批评家提示词」等防翻车点。
2. **T4 / T5 的费用闸门**：会花钱的步骤先报价（张数 / 分辨率 / 预计金额），确认后再执行，不许擅自提规格或重复生成。
3. **T6+ 压实留白（2026-09-20 实测）**：改前量高度做客观指标、用「每处必须恰好命中 1 次」的替换脚本、改前备份、改后裁前两屏目检；实测长图高度 −11%。
4. **可勾选的 AI 味自检清单 + 六条常见坑**，交付前逐条过。

> ⚠️ 效果依赖你的智能体具备浏览器截图、子代理与图片生成能力。没有这些工具时，T1 / T2 / T6 仍然可用。

---

## 📁 项目结构 / Repository layout

```text
.
├── README.md                        # 本导读（中文）
├── README.en.md                     # English edition
├── SKILL.md                         # 主文件：三阶段流程 + 七技法 + 自检清单 + 常见坑
├── references/
│   ├── prompt-library.md            # 各技法完整提示词（英文原版 + 中文变体）+ 待复活区
│   └── applying-to-existing-html.md # 把已有 HTML 报告重做成多版式的完整流水线
└── LICENSE                          # MIT
```

---

## 🙏 出处与致谢 / Source & credit

| 项 | 内容 |
| --- | --- |
| 原文 | **How to turn your AI into a world-class designer** |
| 作者 | **Anshu Chimala**（前 Apple 软件工程与设计团队负责人，12 年） |
| 载体 | Lenny's Newsletter 客座文章，2026-09-01 |
| 链接 | <https://www.lennysnewsletter.com/p/how-to-turn-your-ai-into-a-world> |

方法论与全部原始洞察归 **Anshu Chimala** 与 **Lenny's Newsletter** 所有。本仓库只是「提炼总结 + 工作流落地」，与原作者无隶属关系；若原作者或发布方认为不妥，联系维护者即可移除。

## 📄 License

[MIT](./LICENSE)。原文内容版权归原作者 Anshu Chimala 与 Lenny's Newsletter 所有。

<div align="center">
<sub>AI 味不是「不够好看」，是「太像平均值」。</sub>
<br><br>
<sub>删除比添加更需要品味。</sub>
</div>
