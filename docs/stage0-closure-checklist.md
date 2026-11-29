# 阶段 0 关闭检查清单（A 组长维护）

> 用途：逐项确认阶段 0「立项与开工约束」的退出条件，全部通过后正式关闭阶段 0。
> 原则：每项须有「责任人 + 证据链接 + 确认状态」，不虚报、不代替他人确认。
> 最后更新：2026-11-27

## 一、退出条件总表

| # | 退出条件 | 状态 | 证据 |
|---|---|---|---|
| 1 | 四名成员姓名和组长已登记 | ✅ | [项目章程](project-charter.md#角色确认) |
| 2 | 截止日期及提交入口格式已确认 | ✅ | 截止 2026-12-01 23:41；超星「开始作答」；**两份文件** |
| 3 | 每名成员任务/交付件/交叉审阅对象已确认 | ✅ 4/4 | 见第二节 |
| 4 | 研究问题/假设/数据划分/参数/指标经全组核准 | ✅ 4/4 | 见第三节 |
| 5 | 四份个人 AI 过程记录已建立并记录会话链接 | ✅ 4/4（按 [会话链接规范](session-link-policy.md)：D 分享链接、A/C/B 均为 DSH 导出凭证） | 见第四节 |
| 6 | GitHub 远程公开仓库已创建并连接 | ✅ | <https://github.com/kekan1120/kde-anomaly-detection-course-project> |

## 二、条件 3：任务 / 交付件 / 交叉审阅对象确认

### 2.1 角色与主责交付件（见 [项目章程](project-charter.md)）

| 成员 | 角色 | 主责交付件 | 工作量 |
|---|---|---|---|
| A 林辰旭 | 组长兼理论负责人 | 理论说明、术语表、文献核验、问题与假设、决策与节奏 | 7–10 h |
| B 连昭悦 | 数据与实验设计 | `config_ref.json` 协议、数据字典、参数网格、指标定义 | 7–10 h |
| C 沈伊镄 | 实现与复现 | `04_code/` 实现、核验脚本、`05_results/main/`、环境记录 | 8–11 h |
| D 陈永喆 | 结果分析与论文整合 | 图表、论文初稿与终稿、提交清单 | 8–11 h |

### 2.2 交叉审阅对象（见 [项目章程](project-charter.md#交叉审阅安排)）

| 审阅人 | 被审对象 | 审阅内容 | 已执行？ |
|---|---|---|---|
| A | B | 数据生成协议、划分、参数网格、指标定义 | ✅（A 已交叉核对 `config_ref.json`） |
| B | C | 实现与复现、分数方向、种子与运行日志 | ✅（B 的审计脚本已审 C，12 项 PASS） |
| C | D | 图表、结论与数值、论文整合 | ✅（2026-11-27 完成两轮复核：`06_paper/c_review_of_D.md` + 脚本 `04_code/review_D_numbers.py` 34 项全 PASS；提出 7 条修改并逐条复验关闭；数值层 0 错误、0 跨版本混用） |
| D | A | 理论与公式、文献引用、问题与假设 | ✅ D 已复核（`06_paper/d_review_of_A.md`）；另 C 亦审过 A 的《研究问题与假设》《术语表》（`docs/c_review_of_questions_and_glossary.md`） |

### 2.3 四人确认

> 各成员核对上表「我的主责」「我审谁」无误后，在对应格打勾并填日期。

| 成员 | 确认「我的任务/交付件无误」 | 确认「我的互审对象无误」 | 日期 |
|---|---|---|---|
| A 林辰旭 | ☑ | ☑ | 2026-11-27 |
| B 连昭悦 | ☑ | ☑ | 2026-11-27 |
| C 沈伊镄 | ☑ | ☑ | 2026-11-27 |
| D 陈永喆 | ☑ | ☑ | 2026-11-27 |

## 三、条件 4：研究问题与协议核准

| 核准项 | 依据文档 | A | B | C | D |
|---|---|---|---|---|---|
| Q1–Q3 研究问题无歧义、可操作化 | [research-questions-hypotheses.md](research-questions-hypotheses.md) §1 | ☑ | ☑ | ☑ | ☑ |
| H1–H4 可观测变量与推翻判据 | 同上 §2 | ☑ | ☑ | ☑ | ☑ |
| 符号、得分方向、阈值方向 | 同上 §3 + [glossary.md](glossary.md) | ☑ | ☑ | ☑ | ☑ |
| 数据划分 / 参数网格 / 指标定义 | `04_code/config_ref.json`（**B-v1.1-near**；v1.0 冻结于 tag `v1.0-results-frozen`） | ☑ | ☑ | ☑ | ☑ |
| H1/H4 合并为「带宽敏感性」主线 | [decision-log.md](decision-log.md) #14 | ☑ | ☑ | ☑ | ☑ |

> 注：C 已在 `05_results/main/sanity_checks.md` 中对符号方向与阈值口径做 15 项核验（全 PASS），
> v1.1 分层补充另有 17 项核验（含 C17 不变性、C18 点级嵌套）；13 项结果审计与 12 项交叉审计均 PASS，可作 C 确认的证据。

### B 的核对备注（2026-11-27）

B 已逐项读完 `research-questions-hypotheses.md`、`glossary.md` 与 `04_code/config_ref.json`，
并与 `01_protocol_and_data_dictionary.md` §11 的「假设 → 观测量 → 推翻条件」逐条对齐。
**核准通过**，另记两点建议澄清（不影响签署，请 A 在论文正文定稿时处理）：

1. **H3 的「推翻判据」逻辑过强。** 现写「LOF 未降低密度异质性带来的误报，**或**整体检测表现不如 KDE」，是个 OR。
   而 H3 的陈述是「**不预设** LOF 整体优于 KDE」，所以「LOF 整体指标略逊」本来就在预期之内，不应算推翻。
   实测正落在这一情形：LOF 稀疏簇误报 **4/500 < KDE 11/500**（支持假设），
   但 AUC **0.9990 < KDE 0.9995**（按现有 OR 判据会被误判为「推翻」）。
   建议改为合取：「推翻判据：LOF 在稀疏正常簇误报率上不低于 KDE，**且**在其余指标上也无优势」。
2. **术语表「阈值」条目建议补分位数实现方法。** 现只写「99% 经验分位数」。本协议锁定为
   `numpy.quantile(scores_val, 0.99, method="inverted_cdf")`；若换成默认 `linear` 或 `higher`，
   `n_val=1000` 时验证集超阈数不再是 10，阈值与全部下游指标会整体偏移
   （见协议 §5 与 `04_code/src/kdelof/calibration.py` 的自查）。建议在该条目括注「实现方法见协议 §5」。

---
## 四、条件 5：四份个人 AI 过程记录

| 成员 | 文件 | 会话分享链接 | 状态 |
|---|---|---|---|
| A | [member_A.md](../process-logs/member_A.md) | session-d74f302b-694c-4833-9469-70713f36e171 | 已建，链接已填 |
| B | [member_B.md](../process-logs/member_B.md) | [`member_B_session_export.md`](../process-logs/member_B_session_export.md)（`session-1cb059c6-c439-4395-8649-37a7172bff3a`） | **已建 7 回合，凭证已补填**（B 本人 2026-11-27）|
| C | [member_C.md](../process-logs/member_C.md) | https://github.com/kekan1120/kde-anomaly-detection-course-project/blob/main/process-logs/member_C_session_export.md | **已建，链接已填**（客户端 `/export` 导出的原始会话全文转写） |
| D | [member_D.md](../process-logs/member_D.md) | https://chat.deepseek.com/share/finjt1j2r3rl7znvqf | **链接与真实回合已填** |

> 记录必须是本人账号下同一连续会话的真实交互；不得虚构提示词、模型错误或核验结果。

## 五、关闭判定

全部满足后由 A 在 `PROJECT_STATUS.md` 标记「阶段 0 已关闭」并记录关闭日期：

- [x] 条件 3：四人确认表全部打勾（4/4）
- [x] 条件 4：四人核准表全部打勾（4/4）
- [x] 条件 5：四份记录均有会话凭证（按 [`docs/session-link-policy.md`](session-link-policy.md) 分档：D 分享链接；A/C/B 均为 DSH 导出凭证）——**由 B 本人于 2026-11-27 补填最后一份**

## 六、剩余动作分工

| 动作 | 责任人 | 阻塞下游 |
|---|---|---|
| 填写本清单 2.3 / 三 的确认与核准 | 已完成（C、D 已签） | 阶段 0 关闭 |
| 建 `member_B.md` 真实回合 | B | ✅ 已完成 |
| 补 B、C 会话凭证 | B、C | ✅ 已完成（DSH 导出凭证已入库） |
| 关闭后同步状态 | A | 阶段 1 正式启动 |
