# 论文转学术 PPT（P2P）· 可执行技术配方

> 本配方回应评审 "more complete and rigorous"。SKILL §2 是原则，本文件是可照做的实现。预算紧时**先读本文件再动手**：把"完整严谨"拆成工具调用、代码骨架、自检命令与填满的账本样例。示例值仅演示**填写粒度**，真实案例必须用论文实际内容替换。

## 0. 工具探测（第一步，约 30 秒，禁止臆断）
```python
import importlib, shutil
for m in ("pptx", "fitz", "PIL"):
    try:
        mod = importlib.import_module(m); print("OK", m, getattr(mod, "__version__", "?"))
    except Exception as e:
        print("MISS", m, type(e).__name__)
for b in ("libreoffice", "soffice", "pdftoppm"):
    print("BIN", b, shutil.which(b))
```
有 python-pptx 走 §1；无 office-renderer 无法导出 PDF 时，交可编辑 PPTX + 逐页文本核对表并在 `uncertainties` 写明，不假报"PDF 已核验"。

## 1. 最小代码骨架：主页-证据表驱动的可编辑 PPTX
关键点：每页一个主张，逐页写入 `page_evidence_map`；用真实版式占位符（可编辑），不贴整段文字图片。
```python
from pptx import Presentation
from pptx.util import Inches, Pt
import json, os

pages = json.load(open("/app/work/page_plan.json", encoding="utf-8"))
# pages: [{"idx","title","bullets":[...],"figure":"fig2","claim":"...","source_anchor":"论文3.2节/图2"}]
prs = Presentation()
title_layout = prs.slide_layouts[0]
body_layout  = prs.slide_layouts[1]
for p in pages:
    slide = prs.slides.add_slide(title_layout if p["idx"] == 1 else body_layout)
    title = slide.shapes.title
    title.text = p["title"]
    for ln in (p.get("bullets") or []):
        para = slide.placeholders[1].text_frame.add_paragraph()
        para.text = ln; para.level = 0
        para.font.size = Pt(18)                     # 字号层级一致，不硬塞
    # 备注分离：来源写进 notes，不重复到页面
    slide.notes_slide.notes_text_frame.text = "来源：" + p["source_anchor"]
os.makedirs("/app/output", exist_ok=True)
prs.save("/app/output/presentation.pptx")
```
**硬错误防线**：`bullets` 来自论文要点改写（非整段粘贴）；`figure` 编号与正文引用一致；每页 `source_anchor` 指向论文图/表/章节。缺图源标 `uncertainties`，不画示意图顶替数据。

## 2. 填满的页面证据映射样例（演示粒度；真实案例按论文替换）
```json
{
  "case_id": "<原样回填>",
  "status": "success",
  "method": "P2P",
  "artifacts": {
    "editable_source": "/app/output/presentation.pptx",
    "export": ["/app/output/presentation.pdf"],
    "source_map": "page_evidence_map.json：每页一条 claim+source_anchor；备注含来源"
  },
  "evidence_map": {
    "page-1": {"claim": "本文提出 X 方法解决 Y 问题", "source_anchor": "论文摘要第1-2句"},
    "page-4": {"claim": "方法在数据集 A 上提升 12.3%", "figure": "图3",
               "source_anchor": "论文4.1节 + 图3；数值 12.3% 见表2 第1行"},
    "page-7": {"claim": "消融显示模块 M 贡献最大", "figure": "表4",
               "source_anchor": "论文4.3节表4"}
  },
  "export_checks": {"format": "PPTX/PDF", "resolution": "PDF 矢量",
    "font": "主题字体（探测后填实际字体名）", "color": "RGB", "linewidth": "N/A"},
  "usage_gain_evidence": {"baseline": "基础 Agent 把论文段落整段贴进默认版式，图号与正文错位",
    "quality_delta": "先建 page_plan 逐页主张+来源，再生成可编辑页与分离备注，导出前核对渲染",
    "verification": "page_evidence_map.json 每页可回链；presentation.pptx 逐页可编辑"},
  "uncertainties": [], "human_review_items": [],
  "change_log": [{"step": 1, "action": "抽取 10 页主张与来源，生成可编辑 PPTX", "reason": "覆盖论文主线"}]
}
```
`evidence_map` 应从封面到结论**逐页覆盖**，每页 `claim`+`source_anchor`，不是只写前三页。

## 3. 产物级自检（不是只查 result.json 字段）
```python
from pptx import Presentation
import json, os
prs = Presentation("/app/output/presentation.pptx")
n = len(prs.slides)
ev = json.load(open("/app/output/page_evidence_map.json", encoding="utf-8"))
print("PPTX 页数:", n, "证据映射页数:", len(ev))
assert n >= 5, "页数过少，未覆盖论文主线"
assert len(ev) >= n - 1, "证据映射未逐页覆盖"
assert all(s.shapes.title and s.shapes.title.text.strip() for s in prs.slides), "存在无标题页"
if os.path.exists("/app/output/presentation.pdf"):
    assert os.path.getsize("/app/output/presentation.pdf") > 1000, "PDF 过小"
print("产物级自检 PASS")
```
再运行一次 `python scripts/verify_result.py /app/output/result.json`，两次结论记入 `change_log`。

## 4. 本题"看似完成其实不完整"反模式
- 只做封面+前三页 → 证据映射需覆盖到结论页。
- 整段论文粘进页面 → 改写成要点，字号不硬压。
- 图号与正文引用错位 → 每页 `figure` 对回论文编号。
- 备注重复页面正文 → 备注只放来源与讲解提示。
- 未导出或假报 PDF → 用 §0 探测结果如实填写 `export_checks`/`uncertainties`。
