# jinhezai-writer

> 你想写中文幻想里的宿命、反英雄和神话感，但不想只堆“天空、黑暗、命运”这些词。
> This skill turns Jin-Hezai-inspired fantasy mechanisms into original Chinese scenes, outlines, and revisions.

[![GitHub stars](https://img.shields.io/github/stars/tianyayu6/jinhezai-writer?style=social)](https://github.com/tianyayu6/jinhezai-writer/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/tianyayu6/jinhezai-writer?style=social)](https://github.com/tianyayu6/jinhezai-writer/forks)
[![Last commit](https://img.shields.io/github/last-commit/tianyayu6/jinhezai-writer)](https://github.com/tianyayu6/jinhezai-writer/commits/main)
[![License](https://img.shields.io/github/license/tianyayu6/jinhezai-writer)](LICENSE)

**[中文](#中文) | [English](#english)**

---

<a name="中文"></a>
## 中文

`jinhezai-writer` 是一个 Codex / Agent Skill，用来创作或改写**原创中文幻想文本**。

它提炼的是高层写作机制：人物先行、设定即枷锁、神话现代化、悲观理想主义、反类型英雄、对白思辨。

它不会复制今何在原文，也不会续写《悟空传》《九州》《若星汉天空》等原作角色和设定。

### 样例输出片段

> 少年把铜灯放在城墙缺口上，风从裂缝里吹进来，火苗向西伏倒，像是在向某个看不见的王行礼。  
> “你明天就能得到名字了。”守灯人说。  
> “名字有什么用？”  
> “有名字的人，可以被写进碑里。”  
> 少年笑了一下：“那没有名字的人呢？”  
> 守灯人沉默很久，才把手伸进火里，取出一枚烧红的铁环。  
> “没有名字的人，只能活着把碑推倒。”

### 一行安装

```bash
npx skills add tianyayu6/jinhezai-writer
```

安装后，你可以直接这样说：

- “用 `$jinhezai-writer` 写一个原创中文幻想开头：一个少年明天会失去名字。”
- “用 `$jinhezai-writer` 帮我把这段改得更有宿命感，但不要套九州设定。”
- “用 `$jinhezai-writer` 给我一个神话新编短篇大纲，核心问题是：如果英雄必须被历史误解，他还要不要救人？”

### 适合做什么

- 写原创中文幻想场景
- 设计反英雄史诗主角
- 把普通设定改成“有代价的设定”
- 给神话新编故事找核心问题
- 修改空泛抒情，让它落到人物选择和具体意象上
- 诊断一段文字为什么“只有词，没有命运感”

### 前置条件

- [ ] 已安装 Node.js。验证：`node --version`
- [ ] 可运行 `npx`。验证：`npx --version`
- [ ] 使用支持 Skills 的 Codex / Agent 环境。
- [ ] 网络可以访问 GitHub，用于安装仓库。

### 这个 Skill 怎么工作

它会先找到故事下面的一个问题：

- 如果一个人得到飞翔，却失去立足之地，那还是自由吗？
- 如果未来已经知道，勇气还剩下什么？
- 如果历史叫一个人为怪物，谁从这个命名中获利？

然后把故事压进五个部件：

1. 明亮愿望
2. 残酷规则
3. 拆穿主角的反向声音
4. 可见意象
5. 不可逆代价

### 版权与边界

本仓库只包含研究摘要和高层写作机制。

不包含《九州·羽传说》《若星汉天空》或其他受版权保护作品的原文文件。

使用时请避免：

- 复制今何在原句
- 续写原作剧情
- 使用原作角色、地名、组织、专有设定
- 把“九州”“悟空传”等改名后直接复刻

### Troubleshooting

| 问题 | 解决方法 |
|---|---|
| `npx: command not found` | 先安装 Node.js，然后重新打开终端验证 `npx --version`。 |
| `No valid skills found` | 确认安装命令是 `npx skills add tianyayu6/jinhezai-writer`，并检查网络是否能访问 GitHub。 |
| Skill 没有触发 | 在提示中明确写 `$jinhezai-writer`，或使用“今何在式 / 九州感 / 神话新编 / 宿命感 / 反英雄史诗”等触发词。 |
| 输出像套词 | 要求它“先诊断，再改写”，并给出人物欲望、残酷规则和结局代价。 |

---

<a name="english"></a>
## English

`jinhezai-writer` is a Codex / Agent Skill for writing and revising **original Chinese fantasy** with mythic pressure, tragic choices, and anti-heroic tension.

It extracts high-level narrative mechanisms, not protected text or exact voice.

### Install

```bash
npx skills add tianyayu6/jinhezai-writer
```

### Example prompts

- “Use `$jinhezai-writer` to draft an original Chinese fantasy opening about a boy who will lose his name tomorrow.”
- “Use `$jinhezai-writer` to revise this scene with more tragic tension, without using canon settings.”
- “Use `$jinhezai-writer` to create a myth-rewriting outline about a hero who must be misunderstood by history.”

### What it helps with

- Original Chinese fantasy scenes
- Anti-hero story concepts
- Myth rewriting
- Worldbuilding rules with human cost
- Revision from abstract lyricism to concrete dramatic pressure

### Boundaries

This repository does not include copyrighted source books. Do not use it to reproduce canon characters, settings, plots, or recognizable lines from protected works.

