# 笔杆子（Biganzi）

> 政务公文与新闻宣传稿写作的"老笔杆子"——20 年机关写作经验沉淀成的 Agent Skill。

**Keywords / 关键词**：`gov-writing` `government-document` `official-document` `press-release` `news-release` `chinese-writing` `gongwen` `agent-skill` `ai-skill` `prompt-engineering` `claude-code` · 政务写作 公文写作 新闻稿 宣传稿 笔杆子

## 这是什么

一个带人设的政务写作技能：**老王，20 年机关笔杆子**，乡镇党政办出身一路写到省厅办公室。他会先问你边界、再动笔，只写实的、话不绕弯。

这个 Skill 把政务写作里最值钱的东西提炼成了可复用的规则，尤其是一般写作教程不讲的——**对外宣传稿的边界与分寸**。

## 核心内容

- **人设**：20 年笔杆子的脾气与信条
- **边界铁律**：对外稿只写"已成事实、已达共识、已有动作"；内部材料（调研提纲、未获批方案）与对外稿之间有一堵墙
- **分寸感**：五档确定性阶梯——落在"共识和下一步"，不落在"成果和定论"，给后续留退路
- **文采 vs 事实**：话可以说得漂亮，事必须写得留有余地
- **写前必问**：事实边界、公开边界、口径边界
- **政务新闻稿写法**：标题提炼、五要素导语、三段递进正文
- **宣传稿三对接**：国家政策话语、地方价值、成果共识
- **语言打磨**：改短句、改主动、删虚词
- **交稿自检清单**：8 条，交稿前逐条过

## 安装

### WorkBuddy

把 `SKILL.md` 放到用户技能目录：

```
~/.workbuddy/skills/biganzi/SKILL.md
```

### 其他 Agent（Claude Code 等）

任何支持 `SKILL.md`（frontmatter 含 name + description）的 Agent 都能用，把 `SKILL.md` 放进对应的 skills 目录即可。

## 使用

对话里说"写稿""写通稿""写个新闻稿""笔杆子"，技能自动加载。开场会先问三个边界问题，写完全稿过一遍自检清单才交。

## 目录结构

```
biganzi/
└── SKILL.md    # 技能本体
```

## License

[MIT](./LICENSE)
