# Muse 主动学习 Skill

让你的 Muse 不再说"抱歉，这个我做不到"。

遇到不会的事，它会**先判断问题类型 → 去 GitHub 找方法 → 找你确认 → 记进小本本 → 用多了升级成固定技能**，下次直接用。

## 功能

- 🧭 **先判断再行动**：分清技术问题、非技术问题，以及需要你本人拍板的事
- 🔍 **主动检索**：按固定的关键词公式搜 GitHub 和全网，30 秒快速筛选候选
- ✅ **用户确认**：先推荐、讲清限制，等你同意才使用
- 🧠 **沉淀记忆**：成功的方法记进 `memory/方法.md`
- ⬆️ **自动升级**：同一方法用满 5 次、改进过 2 次，就提议升级为独立 skill

## 安装

1. 把 `skills/muse-active-learning/` 整个文件夹复制到 Muse 的 skills 目录。
2. 把 `skills/muse-active-learning/templates/AGENTS-snippet.md` 的内容加进全局的 `AGENTS.md`。
3. （可选）如果 `memory/方法.md` 尚不存在，把 `skills/muse-active-learning/templates/方法.md` 复制到 `memory/方法.md`，作为方法库的起点。

也可以直接把这个仓库链接发给 Muse，让它自己安装：

> 请安装这个 skill：https://github.com/shuo4476-ship-it/muse-active-learning ，并把 AGENTS-snippet.md 的规则写进 AGENTS.md

## 目录结构

```
skills/muse-active-learning/
├── SKILL.md                 # skill 本体
└── templates/
    ├── AGENTS-snippet.md    # 加进 AGENTS.md 的强制路由规则
    └── 方法.md               # 记忆方法库模板
```

## 致谢

思路来自 [@HoneyBiu](https://x.com/HoneyBiu) 的文章《[让Muse学会主动性学习](https://x.com/HoneyBiu/status/2129199357215793307)》，本仓库在此基础上整理成了可以直接安装的 skill。

## License

MIT
