---
name: story-bank-builder
description: "建一个可复用的故事库：起源、创始人、客户、转变、证明故事，每条挂到主张台账编号和信息屋支柱，并标证据等级。用户说「整理一个故事库」时用。"
metadata:
  version: "today.1"
  today:
    category: marketing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# story-bank-builder（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：写文案时总找不到能用的真实故事
- **用**：想把客户案例整理成可复用素材
- **用**：给每个卖点配一个故事
- **不用**：撰写整篇信息屋（用 message-house-builder）
- **不用**：写广告素材

## 怎么做

1. 按类型收集：起源、创始人、客户、转变、证明。
2. 每个故事写清：谁、原来怎样、转折、结果（带数字最好）、出处。
3. 每条标证据等级：实测 / 用户提供 / 待补出处；挂到对应主张编号与信息屋支柱。
4. 标出还缺哪类故事，提示去补采访。

## 规则

- 不编故事；细节缺就标「待补」。
- 没有出处的证明数字标「待补出处」。
