<p align="center">
  <img src="assets/logo.png" width="160" alt="logo">
</p>

<h1 align="center">漫剧男主 3D 人物建模生图大师</h1>

<p align="center">
  <b>manju-3d-male-studio · v3.4</b><br>
  给 AI 用的 Agent Skill:为现代 / 修仙漫剧生成 UE5 次世代 3D 男主角生图提示词
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.4.0-blue" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="license">
  <img src="https://img.shields.io/badge/format-SKILL.md-orange" alt="format">
</p>

<p align="center">简体中文 · <a href="#english">English</a></p>

---

## 这是什么

一个 [Agent Skill](https://github.com/anthropics/skills)(`SKILL.md` 格式)。装进 AI 助手后,你只要说一句"来一套修仙墨绿松青的男主",它就会按一整套规则输出**可以直接贴进即梦等生图工具**的长提示词。

画面质感对标:**顶级 UE5 次世代 3D 游戏高模 / 半写实 BJD 人偶级 3D CG 渲染**。

> 它只负责**写提示词**,不会自己去生图。

## 能做什么

### 四条核心规则
1. **用户指定的风格优先**:你说要军旅硬汉、民国长衫、赛博机能,就严格按你说的写,不会硬套默认的白衬衫或仙侠袍
2. **默认原创**:每次从零写新的长相、发型、服饰和光影;只有说「快点 / 用预设」时才直接调用内置模板
3. **防撞脸**:用"七元神颜公式"和 7 个骨相五官维度给每个男主单独捏脸。同一部剧里的多个男主,五项特征至少四项要明显不同
4. **去路人感**:现代男主偏中长发、基础单品做高定化处理、不乱加斜挎包、用电影级逆光突出主角

### 内容覆盖

| 轨道 | 内容 |
|---|---|
| 🗡️ **玄幻修仙** | 黑红 / 蓝 / 紫 / 白 / 白金 / 墨绿松青 6 大主色系,加墨灰淡酒红特色系,共 40 套;4 种形制结构;黑白暗纹战靴 |
| 👕 **现代年轻男主**(18–25 岁) | 盐系白衬衫、韩系学院、街头潮酷、文艺复古、春秋轻机能、冬日羽绒大衣,6 个子轨共 52 套 |
| 🤵 **现代成熟男主** | 霸总三件套、丝绒晚宴、新中式立领、老钱休闲、羊绒大衣,20 套高定西服配正装皮鞋 |
| 🎭 **自定义风格** | 军旅、西幻骑士 / 血族、民国、赛博废土、港风机车、古风武将、运动少年等 |
| 🧑‍🎨 **36 款神颜脸谱库** | 分 A–F 六组,可以按编号直接调用 |
| 💇 **发型发色** | 高颅顶空气感毛流,6 大色系 30 种发色 |

### 特殊模式
- **模式 2**:同一个角色锁定长相,只换装或换场景
- **模式 3**:横版 16:9 角色设定卡,三视图 / 四视图加微距细节栏(3A / 3B / 3C 三档)
- **模式 4**:废图诊断,按症状给出修复写法

## 文件结构

```
manju-3d-male-studio/
├── plugin.json                    # Antigravity 插件描述
├── assets/logo.png
└── skills/manju-3d-male-studio/
    ├── SKILL.md                   # 总控:路由表 + 通用规则
    ├── tracks/                    # 分轨手册,按题材只读一份
    │   ├── xianxia.md             #   玄幻修仙
    │   ├── modern-young.md        #   现代年轻
    │   ├── modern-mature.md       #   现代成熟
    │   ├── custom-style.md        #   自定义风格
    │   └── special-modes.md       #   换装 / 设定卡 / 修图
    └── references/                # 词库,按行号精确跳读
        ├── face-archetypes.md     #   36 款脸谱
        ├── hair-face-eyes.md      #   发型、骨相、瞳色
        ├── modern-outfits-shoes.md
        ├── xianxia-robes-boots.md
        └── scenes-and-presets.md  #   场景与 10 套示范
```

`SKILL.md` 里有路由表,AI 会根据你的需求只读对应的那一份手册,不用把整个词库都读一遍,速度快,也省 token。

## 安装

先下载本仓库:点右上角绿色 **Code → Download ZIP** 后解压,或者:

```bash
git clone https://github.com/yun-drift-07/manju-3d-male-studio.git
```

然后按你用的工具选一种方式:

| 工具 | 做法 |
|---|---|
| **Antigravity** | 把整个仓库文件夹复制到 `~/.gemini/config/plugins/`,然后重启 |
| **Claude Code** | 把 `skills/manju-3d-male-studio` 复制到 `~/.claude/skills/` |
| **Codex / Cursor / Gemini CLI 等** | 把 `skills/manju-3d-male-studio` 放到该工具的 skills 目录 |
| **普通聊天 AI**(网页版) | 把 `SKILL.md` 和需要的 tracks 分册内容粘贴进对话 |

## 使用示例

装好后直接对 AI 说:

```
生成一套现代年轻男主浅雾银灰发+牛油果绿学院针织马甲+格纹领带的即梦 9:16 提示词
```

```
生成一套《青岚辞》级修仙墨绿松青雪绒毛领+鹤纹松竹+青玉平安扣+玉笛的即梦 9:16 提示词
```

```
生成一套《镇北王》级墨灰银纱+淡酒红剑穗病态剑修的横版 16:9 四视图+微距细节栏设定卡提示词
```

想要快就加一句「**快点**」,它会直接用内置模板组装。

## 已知不足

- 规则和词库都比较长,对上下文窗口小的模型不太友好
- 主要按即梦调的,其他生图工具效果可能要自己微调
- 修仙和现代以外的风格走"自定义轨道",细节不如默认轨道丰富

欢迎提 Issue 或 PR 一起改进。

## License

[MIT](LICENSE) © 2026 Fujunhao2008

---

<a id="english"></a>

## English

**manju-3d-male-studio** is an Agent Skill (`SKILL.md` format) that turns your AI assistant into a prompt writer for **3D male protagonists in Chinese web-drama / manhua style** (modern & xianxia / cultivation fantasy), targeting a UE5 next-gen game-model / semi-realistic BJD-doll CG look.

**Highlights**
- User-specified style always wins; original output by default, with a "quick" mode that uses built-in presets
- Anti-same-face system: a 7-dimension facial structure framework plus a library of 36 face archetypes
- Tracks: xianxia (40 outfits), modern young (52 outfits), modern mature (20 tailored suits), plus custom styles (military, western fantasy, Republican-era, cyberpunk, etc.)
- Special modes: same-character outfit/scene swap, 16:9 character turnaround sheets, broken-image diagnosis
- Router-based loading: the AI reads only the one track file it needs

**Install:** copy `skills/manju-3d-male-studio` into your agent's skills folder (e.g. `~/.claude/skills/`), or copy the whole repo into `~/.gemini/config/plugins/` for Antigravity.

> Prompts are written in Chinese and tuned for Jimeng (即梦), but work with other text-to-image tools.

License: MIT
