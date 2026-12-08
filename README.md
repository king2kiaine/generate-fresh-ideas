# generate-fresh-ideas

把一份素材裂变成 **5 个可独立成篇的新选题**。输出的是新角度，不是摘要、不是改写、不是同义复述。

一个适用于 TRAE / Claude Code / Cursor 等支持技能加载的客户端的本地技能（skill）。

## 它做什么

丢进一篇文章、一条帖子、一份产品简报、一段引语、一页笔记，甚至一个网页链接，它会用五种创意视角立刻产出 5 个互不重叠的选题角度，并附 2–3 句展开。你选中一个后，可以继续扩写成完整稿件。

五个视角：

1. 🔥 **反向观点** — 挑战原命题成立的条件与反例
2. 📖 **个人故事钩子** — 三拍结构（背景 → 摩擦 → 启示），细节留槽由你替换，绝不替你编造履历
3. 📊 **数据／证据角度** — 用实证开路；素材数据密集时反转为微观算账／单点切片
4. ✅ **实操手册** — 读者今天就能执行的 3–4 个战术动作
5. 🎯 **他们遗漏了什么** — 深挖落地后的二阶连锁反应与隐性成本承担者

## 核心约束

- 第一轮直接给 5 个角度，不先追问平台受众
- 数字与亲历细节都不得编造，未核实的用方括号占位符标出
- 首轮出角度默认不联网
- 默认中文输出

## 安装

### TRAE

项目级（仅当前工作区生效）：

```bash
git clone https://github.com/king2kiaine/generate-fresh-ideas.git
cp -r generate-fresh-ideas/skills/generate-fresh-ideas "/path/to/your-project/.trae/skills/"
```

全局级（所有项目可用，CN 版路径）：

```bash
cp -r generate-fresh-ideas/skills/generate-fresh-ideas ~/.trae-cn/skills/
```

重启或重载 TRAE 后即可触发：`/generate-fresh-ideas`，或直接说「帮我裂变一下这篇的选题」。

### Claude Code

```bash
cd generate-fresh-ideas
/plugin install .
```

或把整个仓库目录放入 Claude 的 plugins 目录。

### Cursor / 其他支持 SKILL.md 的客户端

复制 `skills/generate-fresh-ideas/` 目录到客户端的 skills 加载目录即可。

## 仓库结构

```
generate-fresh-ideas/
├── README.md
├── LICENSE              # MIT
├── plugin.json          # 根清单（TRAE 等）
├── .claude-plugin/
│   └── plugin.json      # Claude Code 清单
├── .gitattributes       # 强制 LF 换行
└── skills/
    └── generate-fresh-ideas/
        └── SKILL.md     # 技能核心指令
```

## 使用示例

输入：

> 裂变一下这篇文章：远程办公导致工程师倦怠，因为分布式团队错过了办公室同事情谊。

输出 5 个角度，例如：

- 反向观点：让工程师倦怠的不是远程办公，而是披着分布式外衣的同步监控
- 个人故事钩子：我删掉 6 个"对齐会议"的那一周，团队交付速度翻了一倍
- 数据／证据：上下文切换的隐性成本——比较日历碎片化与办公室出勤率
- 实操手册：面向工程负责人的 15 分钟远程团队精力审计
- 他们遗漏了什么：缺乏规则的混合办公，比全远程或全坐班更累

然后选一个扩写：「把第 3 个写成一篇公众号文章」。

## License

MIT
