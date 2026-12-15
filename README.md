# M2 自我纠错教学案例库 · 千界花园（M 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `TeX` · 最近推送 2026-12-11 · 21 次提交 · **千界花园 M2 系**
> 🏠 [账户主页](https://github.com/yimeng2026) ｜ 🗂 [全目录 garden-index](https://github.com/yimeng2026/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/yimeng2026/garden-registry)

本会话真实犯过的每一个错的完整经过、根因与修复，公开教学。

**专利**：不立→教学案例属公共品

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 本会话真实犯过的每一个错（假绿/口径混用/仪器 bug/过度更正/引述失真）的完整经过、根因与修复，公开教学 |
| 所属体系 | 千界花园 M2 系 |
| 主语言 | TeX |
| 提交 / 最近推送 | 21 次提交 / 2026-12-11 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `papers/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `papers/` | 《When the Auditor Is Wrong》论文源文件（Markdown + LaTeX） |
| `docs/` | 自我纠错案例、数据纪律、复用矩阵 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |

## 复现命令

```bash
# 语法与结构自检（与 CI 一致）
python3 -m compileall -q .

# 台账校验（与 CI 的 ledger validation 步骤一致）
python3 - <<'PY'
import csv
rows = list(csv.reader(open("ledger/ledger.csv", encoding="utf-8")))
h = rows[0]
need = ["record_id", "research_phase", "operator", "verdict", "notes"]
assert all(c in h for c in need), "ledger 缺少列"
assert all(len(r) == len(h) for r in rows[1:]), "行长度不一致"
assert all(r[h.index("verdict")] in ("通过", "未通过", "跳过", "受阻", "未运行") for r in rows[1:]), "verdict 不在五态内"
assert all(r[h.index("research_phase")] in ("Exploratory", "Confirmatory")
           for r in rows[1:]), "research_phase 非法"
print("ledger OK (%d rows)" % (len(rows) - 1))
PY
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-meta-audit](https://github.com/yimeng2026/garden-meta-audit) | 元审计历史案例 |
| [garden-index](https://github.com/yimeng2026/garden-index) | 目录 |

**完整目录**：[garden-index](https://github.com/yimeng2026/garden-index)
