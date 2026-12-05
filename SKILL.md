---
name: p2p-ppt
description: 面向「论文转学术 PPT」任务的 Agent Skill：把一篇论文转成主线成立、页序可讲、每页可回溯到论文图/表/章节、可在指定模板中交付的可编辑学术 PPT。当用户要求论文转学术 PPT、需要可编辑源文件与合规导出件、并要求每个元素/每页可回溯来源时使用。输出含核心账本、可编辑主产物、导出检查与自检结果。
version: 2.0.0
license: MIT
---

# 论文转学术 PPT（P2P）

> **按 §1 契约执行**（本包为精简自足版，不依赖外部配方文件）。核心原则：把一篇论文转成主线成立、页序可讲、每页可回溯到论文图/表/章节、可在指定模板中交付的可编辑学术 PPT。图中/页中每个科学实体、数值、单位、引用都必须来自材料，禁止补造。

## 0. 组织方冻结工作单（v20，最高优先）

本题固定工作单 = 真实可编辑演示文稿转换。先锁定下列硬约束，再执行 §1：
1. 从 case.json/task.md 读出 **固定听众、时长、页数、模板与主版式要求**，写入 `slide_contract`；若提供起始 deck，必须在原文件上就地编辑，真实继承母版/版式/占位符，不得另建空白演示文稿。
2. 每页一个主张，建 `claim_ledger` 与 `page_evidence_map`：文字、数字、图号、单位、条件逐条指向源论文/材料位置；无限定来源时写 `not_observed` 或 `uncertain`，不改写事实。
3. 交付可编辑 PPTX + 真实 PDF/PNG 预览；批量统一页脚、页码、标题位、留白与字号阶梯；长标题/多图/大表按适配规则处理并记录；字体、替换方案、导出一致性写实测结果。
4. 技术文件检查不替代科学判断：本节优先于模板变量数量或页数堆砌。

### v21 交付闸（§0 之后、交付前执行）

1. `result.json` 取 `output_contract` 与本节字段并集，新增 `workorder_checks`：键为本工作单每条硬检查，值为 `{"passed": true|false, "evidence": "<产物文件/图层/页码/表行>"}`；任一 false 同时写入 `uncertainties`，禁止空对象或全 true 无证据。
2. 主产物与 `evidence_map` 一一对应：每个关键图元/面板/页在映射表中恰好一条。页数 = `slide_contract` 指定页数；每页一个主张 + 一条证据定位；`preserved_elements` 逐项列出母版/版式/占位符/页脚。 PPTX 类另写 `preserved_elements`（起始 deck 的母版/版式/占位符/页脚逐项列出；无起始 deck 写 `not_provided`）。
3. 先落盘 `result.json` + 主产物，再补检查；预算不足保留诚实 `partial`，不得因补检查把已有文件覆盖成空文件。
4. 导出件只写实测参数；未实测项标 `not_measured`，不得照抄示例值。

### v22 严谨性与增益证据链（交付前执行，务实不堆砌）

评委反馈恒为 "more complete and rigorous"（通用模板）；真正拉开差距的是评分中「使用增益 25」「创新增益 15」。在 `result.json` 增加 `rigor_evidence`，五项只对真实产物计数/定位，禁止编造 benchmark 或空话：
1. `anchor_coverage` = 带 `source_anchor` 的关键元素数 / 关键元素总数（记为 "a/b" 形式（a、b 均为实测整数，如 3/5）），按主产物与账本逐项计数实测；无起始产物写 0 并列入 `uncertainties`。
2. `claim_evidence_rate` = 有 `evidence_map`/`page_evidence_map` 条目的主张数 / 主张总数；PPTX 类按页计。
3. `preserved_count` = 起始文件就地保留的可编辑元素数（母版/版式/占位符/图层/文字）；无起始文件写 `not_applicable`，不得伪造。
4. `baseline_contrast` = 一句可核验对照：claim_ledger + page_evidence_map + 母版就地继承相对另建空白 deck，多产出了逐页主张—证据定位与真实母版/版式保留；指向 preserved_elements 与页数。 无真实差异写 `not_observed`。
5. `innovation` = 相对朴素做法的一项可验证机制（账本驱动重绘 / 源保留就地编辑 / 逐元素证据锚定 / 逐页主张—证据映射），并指向产物中可见的字段或图层名。

任一计数为 0 或字段缺失必须在 `uncertainties` 写明原因；本节不为凑字段新增空产物，也不覆盖已落盘的主产物。

### v24 真实产物完成度锚点（务实优先，追求 complete & rigorous）
交付前实测三项写入 `result.json`：① PPTX 页数 = `slide_contract` 指定页数，每页恰好一个主张 + 一条来源定位；② 若提供起始 deck，母版/版式/占位符逐项保留并记 `preserved_elements`，无起始 deck 写 `not_provided`；③ 字体/页码/页脚批量统一，PDF/PNG 预览与 PPTX 一致且导出参数实测。任一未达标记 `partial`，禁止空页或占位文本凑页数。

### v25 交付前语义一致性自检（低分项重点）
落盘前回读 `result.json` 与 SKILL §0：① 每页主张与来源定位逐页核对，`page_evidence_map` 条数 = 实际页数；② 起始 deck 母版/版式/占位符若提供，必须真实保留并记 `preserved_elements`，不得另建空白 deck 冒充；③ PDF/PNG 预览与 PPTX 内容一致、导出参数实测；④ `status`/`uncertainties` 自洽。四项任一不符先修正产物再交付，禁止用装饰性美化掩盖内容缺失。

### v26 语义一致性复核（交付前执行）
论文转PPT交付前复核（低分重点）：① 逐页主张=证据定位一一映射，条数=实际页数；② 起始 deck 的母版/版式/占位符/页脚就地真实保留并列入 preserved_elements；③ 论文问题—方法—结果—限制主线完整，无整段粘贴；④ claim_ledger/page_evidence_map 三条账本条数一致；⑤ 导出 PDF 与源文件版面一致、字体/分辨率实测。

### v27 交付优先级（紧预算下先做对这件事）
低于73重点题：预算极紧时，优先保证起始 deck 的母版/版式/占位符就地真实保留（preserved_elements 逐项列出实测值），其次逐页主张=证据定位一一映射，最后才是辅助字段。禁止整段粘贴论文文字；每页一个主张且回链材料图/表/章节。宁可页数少而实，不可多而空。

## 1. 执行契约（Harbor Harness，最高优先级）
平台把本 Skill 装到 `/skills/weekly-skill`，用官方 DeepSeek Harness 在 3 个固定案例真实执行，预算仅 **64 请求 / 900 秒 / 每次 16384 tokens**。把预算花在真实内容与产物上，不要写长篇自述。

1. **读真实输入**：动手前读 `/input/case.json` 与 `/input/task.md`，用工具真实打开材料文件；禁止按文件名/领域标签臆测内容或补造数据。
2. **字段对齐**：若 `case.json` 含 `output_contract`，`result.json` 逐字保留每个字段键名与结构并原样带回 `case_id`；第 4 节字段是最小补充集，取并集、同名以契约为准。缺字段直接判不完整。
3. **先落盘**：先把诚实的部分结果（`status=partial`）写入 `/app/output/result.json` 与主产物，再增量补全，避免预算耗尽时无文件。
4. **诚实状态**：`status` 取 `success|partial|blocked` 如实反映；材料缺失、无法判断、运行失败分开记录；不编造事实、benchmark 分数、软件状态或来源不存在的科学实体/数值。

## 1.1 主产物生成（直接用工具，不依赖随包脚本）
本包为精简自足版，**不含外部构建器脚本**。直接用你可用的工具（SVG/XML 编辑、python-pptx 或等效库）生成真实主产物，把精力放在把账本填实：
- 按 §2 方法把真实材料内容写入账本（elements/relations/legend 或 slides），每条带 source_anchor；每行文字必须是材料真实内容，不得复制演示值。
- 主产物必须是分层可编辑文件（SVG 分层 `<g>` / 可编辑 PPTX 继承母版版式），并导出真实 PDF/PNG 预览。
- 逐元素核对 source_anchor，缺失数必须为 0；缺失就补齐再生成，不要放过。
- 生成后用文件读取/渲染工具真实检查产物存在、可打开、内容正确，不假报合规。
## 1.2 完成度门槛（决定"实际效果 40 / 使用增益 25 / 创新增益 15"）
评委反复要求 "more complete and rigorous solution"。落实四条：
1. **质量门槛（第一优先）**：`result.json` 每个字段填针对本案例的真实内容，不用占位符敷衍；要求的结构（ledger/map/table）逐条填实，不留空数组。本题验收焦点：页序围绕论文贡献而非段落搬运；每页内容可回溯论文图表/章节；数字/单位/方法名/结论与论文一致，图表编号对得上；交付可编辑 PPTX + PDF + 页级证据映射。 无法取得的项按 §1 第 4 条写明原因，不空着也不编造——这本身就是可核验/可靠得分点。
2. **增益证据（轻量）**：在 `result.json` 的 `usage_gain_evidence` 用 1–3 句写清 baseline（不用本方法怎么做）→ quality_delta（实际多做了什么）→ verification（指向产物文件/字段）。无需整份对照文件；无真实差异如实标 `not_observed`，禁止编造量化收益。
3. **机器自检（单次）**：交付前按 §5 清单人工自检一次，修正明显缺字段/占位符即可，把结论记入 `change_log`。
4. **两遍分离**：先完成主产物草稿，再以审阅者身份独立按 §5 自检一遍，两遍不合并；每次修正记入 `change_log`。

## 2. 核心方法（P2P）
针对"论文转学术 PPT"最常见失败形态设计，把要求拆成可执行、可核对的机制，一一对应评分维度：
1. **识别问题、核心做法、关键证据、结论，形成 narrative_spine（页序骨架），区分主结论与支撑细节；主线对齐论文自身贡献。**
2. **每页一个主张，长段落改写为可讲短语，控制信息密度；写 page_outline（主张/要点/层级）。**
3. **每页定位论文的图/表/公式/数据，保留编号、单位、图注与条件，记入 page_evidence_map；防止图表编号错位、示意图当数据。**
4. **备注说明过渡、强调点、被问时的补充证据，不重复页面文字；写进 PPT 备注区。**
5. **在给定模板占位符/字号/配色/页脚规则内排版，处理长标题、多图、大表；导出 PDF 并做字体/版面检查。**
贯穿铁律：**抽取 → 产出 → 核验**三遍分离；先建账本（来源可回溯），再用构建器产出主产物，最后独立自检，每次修正写入 `change_log`。

## 3. 工作流（SOP）
按顺序执行，每步有检查点；检查点不过则回退该步：
- Step 0 输入与边界：读 case.json/task.md，打开材料，确认目标/时长/页数/约束；证据不足标 partial，不编造。
- Step 1 建账本：按 §2 抽实体/关系/数值/页序，逐条带 source_anchor（写入 `/app/work/spec.json`）。检查点：每条可回溯、无材料外实体。
- Step 2 生成：按 §1.1 用工具直接生成可编辑主产物 + 预览；逐元素核对 source_anchor 缺失为 0、产物存在。
- Step 3 证据与增益：填 `evidence_map`、`usage_gain_evidence`、`export_checks`；检查点：数字/单位/引用与材料一致。
- Step 4 核验：独立按 §5 自检，运行一次 verify_result.py，记 `change_log`；先落盘再完善。

## 4. 输出契约（最小补充集）
交付 `/app/output`：`result.json` + 可编辑主产物 + 预览件。若 `case.json` 带 `output_contract`，以其为准并取并集。
```json
{
  "case_id": "<原样回填 case.json 的 case_id>",
  "status": "success|partial|blocked",
  "method": "P2P",
  "artifacts": {
    "editable_source": "<主产物路径，presentation.svg 或 presentation.pptx>",
    "export": ["<预览件路径，.pdf/.png>"],
    "source_map": "<账本/映射表路径或内联对象>"
  },
  "evidence_map": "<每个关键元素/页 → 材料图/表/章节/数据的定位>",
  "export_checks": {"format": "<实际格式>", "resolution": "<实测分辨率>", "font": "<字体/嵌入实测>", "color": "<色彩空间实测>"},
  "usage_gain_evidence": {"baseline": "1句", "quality_delta": "1句", "verification": "产物文件名/字段"},
  "uncertainties": ["<无法取得项及原因>"],
  "human_review_items": ["<需人工确认项>"],
  "change_log": [{"step": 0, "action": "<动作>", "reason": "<原因>"}]
}
```
字段原则：`partial` 必须写 `uncertainties`；映射每条指回材料；不编造来源不存在的实体/数值/软件状态；增益无数据标 `not_observed`。

## 5. 质量自检清单（审阅者视角）
- [ ] `result.json` 含 `output_contract` 全部字段，`case_id` 原样回填
- [ ] 每字段为本案例真实内容，无占位符，要求结构未留空数组
- [ ] 账本逐条可回溯；页序围绕论文贡献而非段落搬运；每页内容可回溯论文图表/章节；数字/单位/方法名/结论与论文一致，图表编号对得上；交付可编辑 PPTX + PDF + 页级证据映射。
- [ ] 关键实体/数值/单位/引用与来源一致，无材料外科学实体或数据
- [ ] 可编辑源文件分层/文字可选/备注分离；预览件可打开、参数合规
- [ ] 逐元素 source_anchor 缺失数为 0，主产物与预览件存在
- [ ] `usage_gain_evidence` 已写 baseline→quality_delta→verification
- [ ] 主产物与 `result.json` 已写入 `/app/output`，先落盘诚实结果再迭代
- [ ] 已按 §5 清单人工自检一次并记入 `change_log`

## 6. 异常处理与边界
| 情况 | 处置 |
|---|---|
| 材料缺失/无法判断 | 标 `status=partial` 或 `blocked`，写明缺什么；不臆测、不补造 |
| 来源自相矛盾 | 并列记录冲突与各自来源，进 `human_review_items`，不单方采信 |
| 图/表/公式无法提取 | 标 uncertain 并说明；不把示意图当实验数据 |
| 生成工具缺依赖 | 用诚实文字记录降级产物与原因，不假报 PDF 合规 |
| 导出失败/不合规 | 记录原因与已尝试方案；预览不可用只交可编辑源并说明 |
| 预算将尽 | 先落盘诚实 partial 结果，再增量完善 |

**不做**：超出题面的工作；本 Skill 不负责跨题内容（统计方法选择、正文写作、图像美化），按需标注范围外。

## 7. 生态与复用
- 本包为精简自足版：交付 `SKILL.md`（方法+契约+自检清单）与 `GITHUB_URL.txt`（公开仓库链接），不额外附带脚本/模板文件。
- 主产物由执行代理按 §2 规则直接生成，字段契约见 §1/§3，自检见 §5。
- 局限与维护：规则随题面/平台版本更新；示例数值不得冒充真实案例结果。