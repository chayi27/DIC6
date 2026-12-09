# DIC6 研究專案：DietSense 營養特工（Conversational Calorie & Nutrition Intake Domain AI Agent）

本文件為 **DIC6 — Proposed Scheme with Advanced Core Techniques** 研究專案之總覽文件，定義研究背景、作業規範、研究方法論（2020 A–Z SOP）、由上而下（Top-Down）技術研究範疇、候選進階核心技術、文獻回顧標準、Overleaf 論文整合規範、預計目錄結構與研究誠信準則。

> **最終研究目標（Updated Objective）**：本研究不僅產出結構化 Markdown 研究文件，最終成果須能直接生成一份可在 **Overleaf** 中編譯、編輯及持續擴充的正式學術論文專案，形成完整研究鏈結：  
> `Research Evidence → Literature Review → Research Positioning → Proposed Scheme → LaTeX Paper → Compilation → Validation → Academic Deliverables`

> **目前階段進度**：已完成 Stage 01–04（專案初始化、代理治理、20 篇文獻摘要級查證、AI 技術成功路徑分析），現已完成工作流修訂（十階段 Overleaf 整合），等待進入 Stage 05。

---

## 目錄

- [1. 作業資訊與交付項目](#1-作業資訊與交付項目)
- [2. 期末專題背景：DietSense 營養特工](#2-期末專題背景dietsense-營養特工)
- [3. 研究目標（Research Objectives）](#3-研究目標research-objectives)
- [4. 研究方法論：2020 A–Z SOP（M–N–O 核心）](#4-研究方法論2020-az-sopmno-核心)
- [5. 由上而下研究範疇（Top-Down Research Scope）](#5-由上而下研究範疇top-down-research-scope)
- [6. 初步候選進階核心技術（Potential Advanced Core Techniques）](#6-初步候選進階核心技術potential-advanced-core-techniques)
- [7. 文獻回顧與 4 × 5 文獻摘要表規範](#7-文獻回顧與-4--5-文獻摘要表規範)
- [8. 期末報告結構（A–Z SOP）](#8-期末報告結構az-sop)
- [9. 預計專案目錄結構（Planned Project Structure）](#9-預計專案目錄結構planned-project-structure)
- [10. 研究誠信與執行規範（Research Integrity and Execution Rules）](#10-研究誠信與執行規範research-integrity-and-execution-rules)

---

## 1. 作業資訊與交付項目

| 項目 | 內容 |
|---|---|
| **作業名稱** | DIC6 — Proposed Scheme with Advanced Core Techniques |
| **作業類型** | 個人作業 |
| **開放日期** | 2026-12-09 |
| **繳交期限** | 2026-12-12（不允許遲交） |
| **成績比重** | 5% |

### 作業要求（Assignment Requirements）

1. **辨識 AI 技術成功路徑（AI Techniques Success Path）**：從宏觀技術脈絡定位本研究的技術演進方向。
2. **探索潛在核心技術與建立文獻摘要表（Article Summary Table）**：透過原始學術文獻比較分析，篩選具研究價值的進階核心技術。

### 預計交付項目（Deliverables）

1. **DIC6 正式學術論文 PDF**（`deliverables/DIC6_Paper.pdf`，須為實際 LaTeX 編譯結果）。
2. **可獨立編譯之 Overleaf 專案壓縮檔**（`deliverables/DIC6_Overleaf.zip`，根目錄直接包含 `main.tex`）。
3. **Article Summary Table**（4 × 5 文獻摘要比較表及 `deliverables/DIC6_Article_Summary_Table.pdf`）。
4. **Research Infographic**（可編輯 SVG、向量 PDF 與高解析度 `deliverables/DIC6_Infographic.png`）。
5. **AI 研究討論對話紀錄**（`deliverables/DIC6_Conversation.md`）。
6. **最終驗證報告**（`deliverables/validation_report.md`）。

---

## 2. 期末專題背景：DietSense 營養特工

| 屬性 | 說明 |
|---|---|
| **中文名稱** | DietSense 營養特工 |
| **英文名稱** | Conversational Calorie & Nutrition Intake Domain AI Agent |
| **應用領域** | Nutrition AI（營養人工智慧）／ Health Informatics（健康資訊學） |
| **研究領域** | Trustworthy Agentic AI（可信賴代理式人工智慧） |

**DietSense** 是以自然語言對話為基礎的垂直領域 AI 代理人（Domain AI Agent），整合營養領域知識、多來源食品資料庫、數值計算引擎與個人化飲食分析。

### 核心設計原則

> **LLM 負責語意理解與工具協調（Semantic Understanding & Tool Orchestration），Domain Engine 負責數值計算（Numerical Computation）。**

- **研究驗證場域定位**：DietSense 作為核心技術的研究驗證場域（Validation Testbed），長期的 AI 核心技術研究不應侷限於營養領域或單一檢索增強生成（RAG）架構，而應具備可遷移至其他高風險或數值敏感領域的泛化價值。

---

## 3. 研究目標（Research Objectives）

本次 DIC6 研究任務須完成以下八項核心工作：

1. 釐清 AI 核心技術的研究脈絡與演進邏輯。
2. 採用 **Top-Down（由上而下）** 方法定位自身研究發展方向。
3. 辨識 **AI Techniques Success Path（AI 技術成功路徑）**。
4. 找出適用於 DietSense 的**進階核心技術（Advanced Core Techniques）**。
5. 建立具嚴謹學術依據的 **Article Summary Table**。
6. 系統性分析既有研究的優缺點與 **Research Gap（研究缺口）**。
7. 提出具有明確研究價值與新穎性的 **Proposed Scheme（研究方案）**。
8. 產出可供後續期末專題直接沿用的 **Research Infographic（研究資訊圖表）**。

---

## 4. 研究方法論：2020 A–Z SOP（M–N–O 核心）

本研究嚴格遵循課程提供之《2020 A–Z SOP》論文撰寫與研究架構，本次 DIC6 以 **Related Work（相關研究）的 M–N–O 階段**為核心重心：

### M — Methods（既有方法脈絡）

系統性梳理文獻中與研究問題相關的方法分類與技術演進：

- **From Old to New**（由舊至新）
- **From Simple to Complex**（由簡入繁）
- **AI Techniques Success Path**（AI 技術成功路徑）
- **Technology Taxonomy**（技術分類學）
- **Technology Evolution**（技術演進）
- **Top-Down Research Context**（由上而下的研究脈絡）

> 須先完整理解技術演進與既有研究限制，不得直接跳躍假定研究結論。

### N — New Proposed（新趨勢與研究定位）

分析最新技術趨勢並確立本研究的定位與切入點：

- **New Trends**（新興研究趨勢）
- **Research Positioning**（研究定位）
- **Potential Advanced Core Techniques**（潛在進階核心技術）
- **Research Gap**（研究缺口）
- **Potential Novelty**（潛在研究新穎性）

### O — Organize（文獻組織、比較與評論）

以結構化證據整理、比較並評論既有研究：

- **Article Summary Table（4 × 5）**（四篇核心文獻 × 五個比較欄位）
- **Comparative Analysis**（比較分析）
- **Strengths and Weaknesses**（優缺點分析）
- **SWOT Analysis**（SWOT 策略分析）
- **Research Gap Matrix**（研究缺口矩陣）
- **Potential Adoption**（潛在技術採用評估）

> 所有研究定位與技術選擇皆須透過原始文獻證據支持。

---

## 5. 由上而下研究範疇（Top-Down Research Scope）

研究須從較高層級的 AI 技術發展出發，再逐步收斂至 DietSense 的實際科學與工程需求。初步探索範疇涵蓋以下交織領域：

- **Artificial Intelligence（人工智慧）**
  - **Generative AI / LLM**（生成式人工智慧 / 大型語言模型）
  - **Agentic AI**（代理式人工智慧）
  - **Trustworthy AI**（可信賴人工智慧）
  - **Domain AI Agent**（領域 AI 代理人）
  - **Knowledge-Grounded AI**（知識錨定／知識驅動人工智慧）
  - **Uncertainty-Aware Decision-Making**（不確定性感知決策）

> **注意**：上述技術領域彼此具有高度交叉關係，分析時應呈現其交會脈絡，不應強行定義為唯一的技術階層或單一線性發展路徑。

---

## 6. 初步候選進階核心技術（Potential Advanced Core Techniques）

以下三項為初步候選技術方向，**尚須經過完整文獻分析與比較後才能定案**；若文獻顯示存在更適合本專題的核心技術，應提出比較依據與替換理由。

### Technique 1 — Agentic RAG（代理式檢索增強生成）

- **Dynamic Retrieval**（動態檢索）：依任務與對話狀態動態決定是否及何時進行檢索。
- **Multi-source Retrieval**（多來源檢索）：整合多資料庫與異質營養知識來源。
- **Adaptive Routing**（自適應路由）：依據查詢語意與複雜度選擇最適檢索或工具路徑。
- **Evidence Fusion**（證據融合）：整合來自不同檢索源與計算結果的衝突或互補證據。
- **Reranking**（重排序）：提升檢索結果與使用者語意脈絡的相關性。
- **Source Attribution**（來源歸因）：確保輸出結果具備可追溯的資料出處。

### Technique 2 — Uncertainty Quantification（UQ，不確定性量化）

- **Semantic Uncertainty**（語意不確定性）：評估自然語言飲食描述（如份量、烹調方式模糊）所引發的語意歧義。
- **Retrieval Uncertainty**（檢索不確定性）：量化外部知識庫檢索不足或食品比對不確定性。
- **Numerical Uncertainty**（數值不確定性）：刻畫熱量與營養素估算之數值誤差。
- **Uncertainty Propagation**（不確定性傳播）：追蹤語意與檢索階段的不確定性如何傳遞至最終數值計算結果。
- **Confidence Calibration**（信心度校準）：使模型或系統輸出的信心分數與實際準確率對齊。
- **Prediction Interval**（預測區間）：以區間估計取代單點估計，提供更具可信度的營養數值範圍。

### Technique 3 — Uncertainty-Aware Active Clarification（不確定性感知主動澄清）

- **Agentic Reasoning**（代理式推理）：結合環境狀態與不確定性進行多步驟決策。
- **Dynamic Decision-Making**（動態決策）：權衡「直接回答」與「向使用者提問澄清」的時機。
- **Information Gain**（資訊增益）：選擇能最大程度降低總體不確定性的澄清問題。
- **Active Clarification**（主動澄清）：針對關鍵缺失資訊（如食材份量、品牌、烹調油量）發起精準追問。
- **Interaction Cost Optimization**（互動成本最佳化）：在準確度提升與使用者對話輪次負擔之間取得最佳平衡。

---

## 7. 文獻回顧與 4 × 5 文獻摘要表規範

### 文獻蒐集標準

- **優先發表來源**：MIT / MIT CSAIL、IEEE、ACM、Nature、ICLR、ICML、NeurIPS、ACL / EMNLP / NAACL、AAAI、arXiv。
- **時間範圍**：優先採用 **2024–2026 年**最新研究，必要時納入具代表性之早期奠基性論文（Foundational Papers）。
- **初步搜尋關鍵字**：
  - `Agentic AI`、`Agentic RAG`、`Adaptive RAG`
  - `Trustworthy AI`、`Uncertainty Quantification`、`Uncertainty-Aware AI Agent`
  - `Active Clarification`、`Information Gain`
  - `Domain AI Agent`、`Nutrition Dialogue System`、`Nutrition Estimation`

### 單篇文獻必備紀錄欄位

每篇納入分析的文獻皆須完整記錄以下 11 項資訊，嚴禁虛構論文、作者、出版資訊、實驗數據或引用來源：

1. 完整論文名稱（Title）
2. 作者（Authors）
3. 發表年份（Publication Year）
4. 期刊或會議名稱（Journal / Conference）
5. DOI 或原始論文網址（DOI / URL）
6. 研究問題（Research Problem）
7. 提出方法（Proposed Method）
8. 實驗結果（Experimental Results）
9. 優點（Strengths）
10. 研究限制（Limitations）
11. 對本研究之潛在採用價值（Potential Adoption）

### 4 × 5 Article Summary Table 範本

遵循 M–N–O 的 **O 階段**規範，選取四篇最核心代表文獻建立 4 × 5 比較表（其他相關研究另建補充文獻比較表）：

| Article | Method | Strength | Weakness / Limitation | Potential Adoption |
|---|---|---|---|---|
| *TBD (Paper 1)* | *TBD* | *TBD* | *TBD* | *TBD* |
| *TBD (Paper 2)* | *TBD* | *TBD* | *TBD* | *TBD* |
| *TBD (Paper 3)* | *TBD* | *TBD* | *TBD* | *TBD* |
| *TBD (Paper 4)* | *TBD* | *TBD* | *TBD* | *TBD* |

> 評估時不得僅以「功能數量」判斷研究優劣，必須深入分析方法設計、實驗證據、理論或實務限制，以及與本研究問題的關聯性。

---

## 8. 正式學術論文結構與排版規範（A–Z SOP & Overleaf Format）

### 8.1 暫定論文排版標準（Tentative Format）

若老師未指定其他論文格式，暫定採用 **IEEE Conference Paper Template**（[Overleaf IEEE Template](https://www.overleaf.com/latex/templates/ieee-conference-template/grfzhhncsfqn)）：

- **Document Class**：`\documentclass[conference]{IEEEtran}`（暫定標準，不得宣稱為 DIC6 老師強制指定格式）
- **Paper Language**：English（研究過程文件與治理規範使用繁體中文）
- **Compiler / Bibliography**：`pdfLaTeX` + `BibTeX`（IEEE numeric citation `\bibliographystyle{IEEEtran}`）
- **Figure / Table**：向量 PDF（優先）或高解析度 PNG；原生 LaTeX 表格（跨雙欄可使用 `table*`），UTF-8 編碼。
- *(若改用中文論文，須另行採用相容之 XeLaTeX 中文排版方案並驗證字型與模板相容性。)*

### 8.2 強制 A–Z 論文架構（依 `A2Z outline example.pdf`）

正式論文正文應採自然學術論述（A–Z 字母標記保留於研究文件或 LaTeX 註解），尚未完成實驗的段落須明確標記為 `Proposed` 或 `TBD`，嚴禁虛構數據或證明：

### Abstract（A–F）
- **A.** Attention Getter Motivation（動機及引題）
- **B.** But（However 挑戰）
- **C.** Cure（解藥 / 擬議方案）
- **D.** Development（方法設計基礎）
- **E.** Experiments（規劃實驗設計，未實驗前採提案語氣）
- **F.** Findings（預期/已驗證發現，未實驗前不得虛構）

### I. Introduction（G–L）
- **G.** General（現況與宏觀背景）
- **H.** However（現有方法面臨之挑戰與轉折）
- **I.** In Literature（文獻中既有嘗試與分類演進）
- **J.** Judgement（評論各類方法優缺點，SWOT）
- **K.** Keypoint（設計精神、潛在創新與核心貢獻摘要）
- **L.** List the Organization（全文架構說明）

### II. Related Work（M–N–O）
- **M.** Methods（既有問題解法分類：From Old to New, Simple to Complex）
- **N.** New Proposed（新技術趨勢、研究定位與研究缺口）
- **O.** Organize（基於 Judgement 之優缺點評論、SWOT 與 4 × 5 Article Summary Table 歸納）

### III. Proposed Scheme（PA–PM）
- **PA.** Aim = Statement 目標
- **PB.** Based On / Background / Be focus on / Benefit
- **PC.** Cure / Cause（解法及有用原因）
- **PD.** Design 架構（結合與典範轉移重點）
- **PE.** Paper Elements（核心組成要素）
- **PF.** Formulation / Foundation（問題形式化與基礎功能）
- **PG.** Graph（架構圖說明）
- **PH.** How（如何達成設計目標）
- **PI.** Implementation / Interaction among elements（流程圖或虛擬碼）
- **PJ.** Jump to an Example（具體情境範例推演）
- **PK.** Key Points and Contributions（關鍵要點與貢獻）
- **PL.** Later Simulation（後續模擬與實驗規劃）
- **PM.** Mathematical Proof（數學推導或證明，如適用）

### IV. Experiments / Simulation（Q–V）
- **Q.** Quality and Quantity（評估指標）／ **R.** Related methods to compare ／ **S.** Simulation Setup ／ **T.** Tuning parameters ／ **U.** Useful results ／ **V.** Verify effectiveness（未實際執行實驗前，僅可描述規劃設定、基線、指標與研究假設，嚴禁填入虛構數值或圖表）。

### V. Conclusion（W–Z） & References
- **W.** What proposed ／ **X.** eXcel ／ **Y.** Yields ／ **Z.** Zen（未驗證前以 Proposed Contributions、Expected Research Value 與 Future Work 描述）。
- **References**：由 `references/bibliography.bib`（Single Source of Truth）同步至 `paper/references.bib`。

---

## 9. 專案目錄結構與十階段工作流（Project Structure & 10-Stage Workflow）

### 9.1 十階段工作流（Stage-Gate Workflow）

1. **Stage 01**：Project Initialization（已完成）
2. **Stage 02**：Agent Governance（已完成）
3. **Stage 03**：Literature Research and Verification（已完成）
4. **Stage 04**：AI Techniques Success Path（已完成）
5. **Stage 05**：Related Work — Follow M–N–O
6. **Stage 06**：Proposed Scheme（`DESIGN.md`、數學形式化與實驗設計）
7. **Stage 07**：Research Infographics（可編輯 SVG、向量 PDF、高解析度 PNG）
8. **Stage 08**：Overleaf Paper Generation（可獨立編譯之 `paper/` LaTeX 專案）
9. **Stage 09**：Paper Compilation and Validation（編譯與內容/技術/視覺三層驗證）
10. **Stage 10**：Final Deliverables（`deliverables/` 最終交付包）

### 9.2 專案目錄結構

```text
C:\DIC6\
├── README.md
├── DESIGN.md
├── AGENTS.md
├── A2Z outline example.pdf
├── references/
│   ├── papers/
│   ├── article_notes/
│   ├── references.md
│   ├── bibliography.bib          # Single Source of Truth for Citations
│   ├── literature_catalog.csv
│   └── verification_log.md
├── research/
│   ├── literature_search_strategy.md
│   ├── literature_research.md
│   ├── candidate_techniques.md
│   ├── ai_technology_landscape.md
│   ├── success_path.md
│   ├── success_path_comparison.md
│   ├── research_positioning_draft.md
│   ├── success_path_evidence_matrix.csv
│   ├── success_path_diagram_spec.md
│   ├── related_work_MNO.md       # Stage 05+
│   ├── article_summary_table.md  # Stage 05+
│   └── research_gap.md           # Stage 05+
├── figures/
│   ├── success_path.{svg,pdf,png}
│   ├── research_positioning.{svg,pdf,png}
│   └── proposed_scheme.{svg,pdf,png}
├── paper/                        # Stage 08 Overleaf LaTeX Project
│   ├── main.tex
│   ├── sections/
│   │   ├── abstract.tex
│   │   ├── introduction.tex
│   │   ├── related_work.tex
│   │   ├── proposed_scheme.tex
│   │   ├── experiments.tex
│   │   └── conclusion.tex
│   ├── tables/
│   │   ├── article_summary.tex
│   │   └── research_gap.tex
│   ├── figures/
│   │   ├── success_path.pdf
│   │   ├── research_positioning.pdf
│   │   └── proposed_scheme.pdf
│   └── references.bib
├── conversations/
└── deliverables/                 # Stage 10 Final Deliverables
    ├── DIC6_Paper.pdf
    ├── DIC6_Overleaf.zip
    ├── DIC6_Infographic.png
    ├── DIC6_Article_Summary_Table.pdf
    ├── DIC6_Conversation.md
    └── validation_report.md
```

---

## 10. 研究誠信與執行規範（Research Integrity and Execution Rules）

1. 採用 **Top-Down** 研究方法，由宏觀 AI 技術脈絡收斂至具體問題。
2. 嚴格遵循 **2020 A–Z SOP** 架構，特別是 **M–N–O** 相關研究分析規範。
3. 以**原始學術文獻**作為所有研究論點與技術選擇的依據。
4. **不得將初步候選技術直接視為最終研究結論**，須經比較與論證後定案。
5. **嚴禁虛構**任何論文、作者、出版資訊、研究成果或實驗數據。
6. 不得未經完整文獻分析便宣稱「首創（First / Novel）」。
7. 明確區分 **Existing Research（既有研究）**、**Proposed Method（提出方法）**、**Expected Results（預期結果）** 與 **Verified Results（已驗證結果）**。
8. 不得混淆**研究方法（Research Methodology）**、**系統功能（System Features）** 與 **軟體開發工具（Software Tools）**。
9. 所有研究圖表（Infographic / SVG）必須與內文研究內容完全一致。
10. 完整保留研究討論過程與架構決策紀錄。
11. 優先考量**研究可重現性（Reproducibility）**及後續**工程交接（Engineering Handoff）**清晰度。
#   D I C 6  
 