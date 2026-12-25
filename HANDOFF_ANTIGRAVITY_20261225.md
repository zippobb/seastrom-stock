# Antigravity 任务交接文档（ashare-pick5 · 2026-12-25）

> **接手说明**：请先阅读本交接文档，再查阅 [A股选股系统技术手册.md](./A股选股系统技术手册.md) 的**前半部（Part I ~ Part IV，约 208 行）**即可掌握全部现行口径、铁律与禁区。手册后半部（Part V Archive，4,752 行）为只读历史归档，**无需通读**，仅在溯源时检索。

---

## 1. 项目目标与用户核心诉求

- **系统**：`ashare-pick5`（A 股日频收盘后观察池选股，输出 Top5，用户重点关注 **Top1**，T+1 择机买入博取短期 `fwd2~fwd5` 收益）。
- **当前阶段目标**：
  1. 先按用户最新同花顺自选股更新观察池（**本地回测池已完成**，ECS 线上池待确认后同步）；
  2. 在**本地 Windows 环境**跑通最新观察池 + 现行完整规则（87.5 基础分 + MA120 熊市开关 + 流通市值加权 `sf_boost` + 375 白名单轮动）的**基线回测**（ECS 性能有限，不在 ECS 跑重回测）；
  3. 后续基于基线结果推进 TOP1 短线打分优化与线上同步。

---

## 2. 已完成事项（截至 2026-12-25 23:25）

### 2.1 技术手册重构与正式替换
- **文件路径**：`C:\Users\ROG\WorkBuddy\2026-10-12-00-13-52\docs\A股选股系统技术手册.md`
- **状态**：已正式替换为 **v2.0**（共 4,960 行 / 718,739 字节）：
  - 前半部（Part I ~ Part IV）：现行单一事实源（SPEC LIVE）、统一铁律总表、已证伪禁测索引、未回测变更与待办台账；
  - 后半部（Part V）：原手册 4,752 行原文 100% 无损保留（SHA-256 校验一致）。
- **待顺手清理**：同目录下的临时文件 `A股选股系统技术手册_v2草案.md` 可直接删除。

### 2.2 本地回测观察池已更新为 76 只
- **源文件**：`C:\同花顺远航版\bin\users\mx_549867272\SelfStockCache.json`（`ModifyTime: 20261224135659`，`Count: 76`）
- **已更新目标**：`C:\Users\ROG\WorkBuddy\2026-10-12-00-13-52\work\fullcal\cfg\observation_pool.csv`（76 只，`as_of_date = 2026-12-25`，**0 只 ST**）
- **较原 73 只池的变动（保留 64 / 新增 12 / 移除 9）**：
  - **新增 12 只**：
    - `688433.SH` 华曙高科、`300346.SZ` 南大光电、`603667.SH` 五洲新春、`002104.SZ` 恒宝股份
    - `301047.SZ` 义翘神州、`688772.SH` 珠海冠宇、`002396.SZ` 星网锐捷、`002338.SZ` 奥普光电
    - `688120.SH` 华海清科、`603129.SH` 春风动力、`600726.SH` 华电能源、`002594.SZ` 比亚迪
  - **移除 9 只**：
    - `688698.SH` 伟创电气、`688660.SH` 电气风电、`001309.SZ` 德明利、`688260.SH` 昀冢科技、`003040.SZ` 楚天龙
    - `301052.SZ` 果麦文化、`605488.SH` 福莱新材、`002343.SZ` 慈文传媒、`603186.SH` 华正新材
- **注意**：`work\pool73_local\observation_pool.csv` 保持原 73 只未动；**ECS 线上池尚未同步**。

### 2.3 已核对的本地回测脚本口径（`work\fullcal\bt_full_local.py`）
- 权重常量已对齐 2026-12-15 线上版：`MF_MAX=20.0`, `FUN_MAX=10.0`, `MOM_MAX=12.5`, `TEC_MAX=20.0`, `SF_MAX=15.0`, `MV_MAX=10.0`（基础满分 **87.5**）。
- 扣分与轮动常量：`BEAR_PEN=30.0`、`B2_POS20=85.0`、`B1_US_ATR=0.7`、`ROT_RS_MAX=30.0`、`ROT_SOFT_W=30.0`、`ROT_MIN_CAND=3`、`ROT_STEPS=(('rank',5), ('rank_acc',10), ('rank_r10',10))`、`ROT_OFF_MKT=-1.0`。
- 硬门槛已确认（同时解答了手册 v2.0 Part IV §4.3 的两项待核对点）：
  - `MIN_MV`：**10 亿**（`bt_full_local.py:262`，`if not mc or mc < 10: continue`）
  - `pool_screen` 筛选：`POOL_SCREEN_TOP = 40`、`POOL_SCREEN_MAX_POS = 80.0`（`bt_full_local.py:46-47, 218-227`）
  - `ELAST_MIN = 18.0`，ST 剔除。
- `work\fullcal\scripts\br.py` 已对齐 `MA120`。

---

## 3. 启动本地回测前必须解决的 3 处阻塞缺口

> **切勿直接跑现有 `bt_full_local.py`**，否则 12 只新增票会因市值缺失被第 262 行静默全部剔除。

| # | 阻塞项 | 现状核查结果 | 影响与处理要求 |
|---|---|---|---|
| **1** | **12 只新增票缺失市值 / 财务 / 资金流历史** | `work\fullcal\aux\{mv_hist, fin_hist, income_hist, fin2_hist}.csv` 与 `work\fullcal\mf\mf_pool.csv.gz` 仅含旧 73 只（新增 12 只覆盖率 **0/12**）；`elasticity_latest.csv` 已 **12/12** 覆盖 | 必须先通过 tushare 或 ECS（`work\rule9\ecs.py`）补齐 12 只新增票的历史市值、PIT 财务与资金流，并合并进 `aux/` 与 `mf/` |
| **2** | **本地日线日期滞后 & `sfs.py` 未切流通市值加权** | `work\fullcal\hist\daily_*.csv` 共 735 日，止于 **`20261214`**（缺 `12-15 ~ 12-25`）；`work\fullcal\scripts\sfs.py` 仍是旧**等权**口径；`work\fullcal\side\score_*.json` 留有 229 期旧缓存（`20260105~20261214`） | 补齐 `12-15 ~ 12-25` 日线与流通市值 `circ_mv`；参考 `work\dash_mobile\subfamily_strength_weighted.py` 将 `scripts\sfs.py` 切至流通市值加权；清空或新建输出目录避免命中旧 `side\score_*.json` 缓存 |
| **3** | **ECS 线上未同步 + 历史未提交代码风险** | ECS 线上仍是 73 只池；`/var/lib/ashare-pick5-results` 有 12-15 的 3 个本地提交未 push（`8009ad4`/`73953f2`/`b81ba80`）；`/opt/stock-automation/ops/subfamily_strength.py`（12-25 改造）未 commit | 确认线上同步时机后再操作 ECS；切记先 commit/push 发布仓改动，避免自动流水线 rebase 失败执行 `git reset --hard origin/main` 丢失改动 |

---

## 4. Antigravity 推荐执行步骤

1. **确认数据源与同步范围**（如需向用户确认）：
   - 确认本地 tushare token 路径（或走 `work\rule9\ecs.py` 从 ECS 拉取历史数据）；
   - 确认是否先跑完本地 76 只池基线回测，再把 76 只新池同步至 ECS 线上。
2. **补齐本地数据与脚本**：
   - 为 12 只新增票补齐 `mv_hist.csv`、`fin_hist.csv`、`income_hist.csv`、`fin2_hist.csv`、`mf_pool.csv.gz`；
   - 补齐 `hist/daily_20261215.csv ~ daily_20261225.csv` 与 `index_csi1000.csv`、对应 `circ_mv`；
   - 同步 `work\fullcal\scripts\sfs.py` 为 12-25 流通市值加权口径（可对照 `work\dash_mobile\subfamily_strength_weighted.py`）。
3. **本地运行 76 只池全口径基线回测**：
   - 清空 `work\fullcal\side\score_*.json`（或写到新目录如 `side_pool76/` 保留旧 73 只对照）；
   - 运行 `work\fullcal\bt_full_local.py`（支持分片并行：`python bt_full_local.py START END SHARD NSHARD`）；
   - 按回测铁律汇总输出基线指标：**Top1 / Top2 / Top5 × fwd2 / fwd3 / fwd5 + 逐日 rank IC + 全样本裸 t + 非重叠抽稀 t**，并拆分牛市 / 熊市（MA120）与分年表现。
4. **ECS 线上同步与仓库清理（待用户授权）**：
   - 同步 76 只 `observation_pool.csv` 到 `/opt/stock-automation/scanner/config/observation_pool.csv`；
   - 同步修改 `strategy_v2.json` 的 `universe.expected_observation_pool_count`：`73 → 76`（否则 scanner 抛 `ValueError`）；
   - 统一用 `/opt/stock-automation/scanner/venv/bin/python` 按顺序执行换池 6 步 SOP：`theme_qc.py` → `build_theme_valid.py` → `theme_rotation.py` → `theme_universe_scan.py` → `pool_screen.py` → `pool_scored.py`；
   - 清理并提交/推送 12-15 与 12-25 的遗留代码改动。
5. **同步更新技术手册**：
   - 将 76 只池、已确认的 `MIN_MV=10` / `pos60<=80`、基线回测结论更新至 `docs\A股选股系统技术手册.md` 前半部，并在文末变更记录追加一行。

---

## 5. 不可违背的铁律与禁区速查

- **业务铁律**：永远剔除 ST / *ST；**不以「成交额过低无法交易」设门槛/剔票/降级**；不因基本面差或高位飞刀（`dma≥2`）降级/剔除/建议回避；不因 Top5 市值偏小降权或回退；不做择时/仓位/止损止盈；股性与题材阶段仅作展示标签不进打分。
- **回测铁律**：禁止 `fwd1`（最短 `fwd2`）；T+1 开盘买（剔一字涨停）、当日 VWAP 卖；`pct_chg` 链式复权；**回测与上线判据一律不扣交易成本**（成本敏感性仅作参考展示）；中证 1000 或同日等权超额；必报 **IC + fwd2/3/5 + 裸 t + 抽稀 t + Top1/Top2/Top5**；抽稀 `|t| < 2` 或裸 t 与抽稀 t 冲突时一律判「证据不足、不动」。
- **禁止重提/重测**：纯 KDJ 底背离（§6.27~§6.39）、基本面软打分 6 变体、弹性进权重、剔高位飞刀/等回调、不对称提前止损、剔除长期跑输细分族/行业弱票、研报标题定族、股性「优异」档、熊市因子②（加速+放量）。
- **本机环境**：Python 3.14.3 已就绪；ECS 仅能走阿里云云助手（`work\rule9\ecs.py`，上传用 `ecs_put2.py` 并核对 `wc -c`/`md5sum`，Git Bash 需 `export MSYS_NO_PATHCONV=1`）。
