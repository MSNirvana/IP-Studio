---
name: user-mori
description: 为 Mori 生成可复用的中文配图 Skill。
visibility: public
template_repo: https://github.com/MSNirvana/lumenoid-illustrations.git
target_repo: MSNirvana/IP-Studio
folder_name: user-mori
---

# Mori Skill

## 核心定位

把 Mori 封装成一个可复用 Skill 包，供后续 Skill 生成、内容工厂和配图任务直接复用。

## 模板来源

- 基础模板：`lumenoid-illustrations`
- 模板仓库：`https://github.com/MSNirvana/lumenoid-illustrations.git`
- 发布目标：`MSNirvana/IP-Studio`
- 文件夹命名：`user-mori`

## 必读参考

- `references/ip-profile.md`
- `references/style-rules.md`
- `references/prompt-template.md`
- `references/qa-checklist.md`
- `references/template-defaults.md`

## 固定规则

- 角色识别点必须稳定
- 构图简洁，适合正文配图
- 主体轮廓清晰，便于连续复用
- 眼部或面部识别点保持稳定，不随意切换

## 输出要求

- 先保持角色识别点稳定，再做动作和构图变化。
- 一张图只表达一个核心结构。
- 不要把正文和大标题塞进图里。
