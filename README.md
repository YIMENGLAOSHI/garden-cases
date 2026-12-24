# M2 自我纠错教学案例库 · 千界花园（M 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `TeX` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-cases/commits/main) · **千界花园 M2 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

本会话真实犯过的每一个错的完整经过、根因与修复，公开教学。

**专利**：不立→教学案例属公共品

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 本会话真实犯过的每一个错（假绿/口径混用/仪器 bug/过度更正/引述失真）的完整经过、根因与修复，公开教学 |
| 所属体系 | 千界花园 M2 系 |
| 主语言 | TeX |
| 提交 / 最近推送 | 27 次提交 / 2026-12-15 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `SECURITY.md` `docs/` `ledger/` `papers/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 状态与许可

- **状态**：🟢 活跃 —— GitHub `archived=false`，默认分支 `main`。上表「提交 / 最近推送」是 2026-12-15 的快照，之后每次提交都会改变它。
- **许可**：双许可，以 [LICENSE](LICENSE) 为准 —— 文档与模板（README、`docs/`、`templates/` 等）**CC BY 4.0**；源代码、脚本与测试等代码内容 **MIT**（本仓当前没有脚本，论文源文件为 `papers/` 下的 Markdown + LaTeX）。GitHub 许可证识别结果为 Other（自定义双许可文本），不是单一 SPDX 许可证。
- **归属与安全**：体系归属与署名见 [NOTICE.md](NOTICE.md)；漏洞请按 [SECURITY.md](SECURITY.md) 私下报告，不要开公开 issue。

## 目录说明

| 目录 | 用途 |
|---|---|
| `papers/` | 《When the Auditor Is Wrong》论文源文件（Markdown + LaTeX） |
| `docs/` | 自我纠错案例、数据纪律、复用矩阵 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写（当前仅表头，无判定行） |

## 复现命令

```bash
# 语法与结构自检（与 CI 一致）
python3 -m compileall -q .

# 台账校验（与 CI 的 ledger validation 步骤一致）
python3 - <<'PY'
import csv
rows = list(csv.reader(open("ledger/ledger.csv", encoding="utf-8")))
need = ["record_id","date","project","batch","research_phase","operator",
        "prereg_commit","raw_file","raw_sha256","verdict","notes"]
miss = [c for c in need if c not in rows[0]]
assert not miss, "missing %s" % miss
i = rows[0].index("verdict"); ip = rows[0].index("research_phase")
for r in rows[1:]:
    assert len(r) == len(rows[0]) and r[i] in ("通过","未通过","跳过","受阻","未运行") \
        and r[ip] in ("Exploratory","Confirmatory"), r
print("ledger OK")
PY
```

已在本机（Linux，Python 3.13）跑通：`compileall` 无输出、台账校验输出 `ledger OK`（台账当前 0 行判定）。本仓没有可执行脚本，论文需自行用 LaTeX 工具链编译。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-meta-audit](https://github.com/YIMENGLAOSHI/garden-meta-audit) | 元审计历史案例 |
| [garden-index](https://github.com/YIMENGLAOSHI/garden-index) | 目录 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
