# today-story-bank-builder

```yaml
skill: story-bank-builder
repo: https://github.com/AlibabaDamo888/today-story-bank-builder
for: Today (todayai.cn) local skill
category: marketing
what: "建一个可复用的故事库：起源、创始人、客户、转变、证明故事，每条挂到主张台账编号和信息屋支柱，并标证据等级。"
use_when:
  - "写文案时总找不到能用的真实故事"
  - "想把客户案例整理成可复用素材"
  - "给每个卖点配一个故事"
not_for:
  - "撰写整篇信息屋（用 message-house-builder）"
  - "写广告素材"
triggers:
  - "整理一个故事库"
  - "我们有哪些能用的故事"
  - "客户案例整理一下"
  - "给卖点配故事"
skill_path: ~/.today/skills/user/story-bank-builder/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-story-bank-builder.git ~/.today/skills/user/story-bank-builder
commands:
  - "读 references/upstream-skill.md 的完整流程（aaron-he-zhu/aaron-marketing-skills）"
input: "已有案例、访谈、品牌材料"
output: "分类故事库（含标签与证据等级）"
runtime: "纯提示词"
upstream: https://github.com/aaron-he-zhu/aaron-marketing-skills
upstream_stars: "3330"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)（2026-12-28：3330 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-story-bank-builder.git ~/.today/skills/user/story-bank-builder
```

「帮我建一个按支柱挂好的故事库」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/skill-contract.md
references/tale-benchmark.md
references/upstream-skill.md
```

## 致谢

- 上游：[aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
