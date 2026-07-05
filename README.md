# Goal Prompt Grill

`goal-prompt-grill` 是一个面向 Codex Goal 模式的提示词生成技能。它先用访谈方式对齐任务目标、边界、验收标准和真实阻塞条件，再生成可直接粘贴到 `/goal` 的完整目标包。

当前版本：`v0.1.0`

这个技能适合下面这些场景：

- 帮 Codex 写 Goal 模式提示词。
- 把复杂任务整理成目标、背景、关键行为、边界和验收标准。
- 避免 Goal 写得过度防御，导致 Codex 因普通不确定性频繁停工。
- 避免 Goal 写得过度宽泛，导致模型理解不到位或交付质量差。
- 在具体仓库、模块、实验包或数据任务里，先核实本地真相源，再生成可执行 Goal。

## 核心能力

- 默认先访谈，一问一答，每次只问一个关键问题。
- 涉及专业术语时，按“先翻译术语、再解释为什么问、最后给推荐答案”的方式提问。
- 默认输出一段完整 Goal 目标包，不主动拆成短目标和后续消息。
- 默认只给一个推荐版；只有用户要求比较，或任务明显存在“探索推进 vs 严格落地”的张力时，才给两版。
- 对本地路径、仓库、实验包、模块、命令、产物和错误日志设置真相源门禁，避免凭记忆或幻觉写入未核实细节。
- 只把少数真实硬阻塞写进 Goal，普通不确定性要求 Codex 先自主探查、验证、提出假设并继续推进。

## 安装

将技能目录复制到 Codex 技能目录：

```bash
mkdir -p ~/.codex/skills
cp -R goal-prompt-grill ~/.codex/skills/
```

如果你使用的是其他技能目录，也可以把 `goal-prompt-grill/` 放到对应的 skills 路径下。

也可以安装指定版本：

```bash
git clone --branch v0.1.0 https://github.com/hutaodehu/goal-prompt-grill.git
mkdir -p ~/.codex/skills
cp -R goal-prompt-grill/goal-prompt-grill ~/.codex/skills/
```

## 使用

可以显式调用：

```text
$goal-prompt-grill 帮我把这个任务整理成 Codex Goal
```

也可以用自然语言触发：

```text
帮我写一个 Codex Goal，先和我对齐边界。
```

```text
把这个任务整理成 Goal 模式提示词，不要让 Codex 过度防御。
```

## 仓库结构

```text
.
├── LICENSE
├── README.md
└── goal-prompt-grill
    ├── SKILL.md
    └── agents
        └── openai.yaml
```

## 许可证

本项目使用 MIT License。详见 [LICENSE](LICENSE)。
