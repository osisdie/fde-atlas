<div align="center">

# FDE Atlas

[![Deploy Pages](https://github.com/osisdie/fde-atlas/actions/workflows/pages.yml/badge.svg)](https://github.com/osisdie/fde-atlas/actions/workflows/pages.yml)
[![Skill Tree](https://img.shields.io/badge/skill_tree-live-2ea44f?logo=githubpages&logoColor=white)](https://osisdie.github.io/fde-atlas/)
[![Content: CC BY 4.0](https://img.shields.io/badge/content-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Code: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Languages](https://img.shields.io/badge/lang-EN_%7C_%E7%B9%81%E4%B8%AD-orange.svg)](README.zh-TW.md)
[![Updated](https://img.shields.io/badge/updated-2026--11-informational.svg)](docs/jobs-2026-11.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![GitHub stars](https://img.shields.io/github/stars/osisdie/fde-atlas?style=social)](https://github.com/osisdie/fde-atlas/stargazers)

**Forward Deployed Engineering（前線部署工程）學習地圖：教學、技能樹、職缺，以及進階 AI FDE（Palantir 式部署）的發展方向。**

[English](README.md) · **繁體中文**

[🌳 互動技能樹](https://osisdie.github.io/fde-atlas/) · [學習路徑](docs/learning-path.md) · [角色](docs/roles.md) · [職缺（2026-11）](docs/jobs-2026-11.md) · [洞見](docs/insights.md)

</div>

---

## 一眼看懂技能地圖

四個等級、五條技能分支，箭頭從前置技能指向它解鎖的技能。這是簡化版，列出 35 項技能中的 22 項。

```mermaid
flowchart LR
    subgraph L1["第 1 級 · 基礎"]
        direction TB
        py["🐍 Python 與 API"]
        llm["🧠 LLM 基礎"]
        prompt["💬 Prompt 與 context"]
        write["📝 技術寫作"]
        domain["🏭 領域知識"]
    end
    subgraph L2["第 2 級 · Builder"]
        direction TB
        integ["🔌 企業系統整合"]
        agents["🕹️ Agents 與工具"]
        rag["🔎 RAG 與檢索"]
        sec["🔐 資安與資料"]
        discover["👂 客戶需求探索"]
        decomp["🧱 問題拆解"]
    end
    subgraph L3["第 3 級 · Deployer"]
        direction TB
        prod["🛡️ 上線強化"]
        evals["🎯 Evals 與評審模型"]
        cost["💰 成本工程"]
        comply["⚖️ 法遵"]
        scope["📐 範疇與基準線"]
        pilot["🚩 試點與第一刀"]
        adopt["📣 導入與 ROI"]
    end
    subgraph L4["第 4 級 · 進階 AI FDE"]
        direction TB
        ontology["🕸️ Ontology 語意層"]
        autonomy["🪜 自主度階梯"]
        mission["🛰️ 關鍵任務部署"]
        loop["♻️ 現場 → 產品"]
    end
    py --> integ
    llm --> agents
    prompt --> agents
    prompt --> rag
    llm --> sec
    write --> discover
    write --> decomp
    domain --> discover
    integ --> prod
    agents --> evals
    rag --> evals
    agents --> cost
    sec --> comply
    discover --> scope
    decomp --> pilot
    discover --> adopt
    integ --> ontology
    evals --> autonomy
    prod --> mission
    comply --> mission
    pilot --> loop
    adopt --> loop
    class py,integ,prod,ontology eng
    class llm,prompt,agents,rag,evals,cost,autonomy ai
    class sec,comply,mission trust
    class write,discover,decomp,scope,pilot,adopt,loop dlv
    class domain dom
    classDef eng fill:#DCE8F5,stroke:#2C5F8F,stroke-width:2px,color:#1E292D
    classDef ai fill:#E8E0F5,stroke:#6A4C9C,stroke-width:2px,color:#1E292D
    classDef trust fill:#F6DEDE,stroke:#A83636,stroke-width:2px,color:#1E292D
    classDef dlv fill:#D8EFE5,stroke:#1D7356,stroke-width:2px,color:#1E292D
    classDef dom fill:#F6E7CF,stroke:#B5700F,stroke-width:2px,color:#1E292D
    style L1 fill:#F4F6F2,stroke:#9AA8A0
    style L2 fill:#F4F6F2,stroke:#9AA8A0
    style L3 fill:#F4F6F2,stroke:#9AA8A0
    style L4 fill:#F4F6F2,stroke:#9AA8A0
```

<p align="center"><a href="https://osisdie.github.io/fde-atlas/"><img src="docs/assets/skill-map.png" alt="互動 FDE 技能地圖：選角色路線、點技能看細節" width="880"></a><br><sub>▶ <a href="https://osisdie.github.io/fde-atlas/">開啟互動地圖</a>：全部 35 項技能、角色路線、學習資源與進度追蹤（頁面可切中文）。</sub></p>

## 目錄

- [一眼看懂技能地圖](#一眼看懂技能地圖)
- [FDE 是什麼？](#fde-是什麼)
- [一段話的洞見](#一段話的洞見)
- [角色家族](#角色家族)
- [技能樹（4 層 × 5 分支）](#技能樹)
- [學習路徑](#學習路徑)
- [參考課程](#參考課程)
- [職缺市場快照（2026-11）](#職缺市場快照2026-11)
- [Repo 結構](#repo-結構)
- [貢獻](#貢獻) · [授權](#授權)

## FDE 是什麼？

**Forward Deployed Engineer（FDE）** 是**直接進到客戶環境裡寫程式**的軟體工程師。他們把一個通用平台（Palantir Foundry／AIP、Claude、GPT、Databricks……）變成真的在線上跑、能解決某個客戶實際問題的系統，再把現場學到的東西帶回產品。

| | 軟體工程師 | 解決方案架構師／SE | **FDE** |
|---|---|---|---|
| 寫正式上線的程式 | ✅ | 很少 | ✅（在客戶的技術環境裡） |
| 跟客戶對話 | 很少 | ✅（售前） | ✅（售前＋售後，天天） |
| 對商業結果負責 | ❌ | 部分 | ✅（導入率、ROI） |
| 成功指標 | 功能上線 | 成交 | **工作負載上線＋價值可量化** |

這個角色是 Palantir 在 2010 年代發明的（FDSE，內部暱稱「Delta」）。2024–2026 年前沿 AI 實驗室重新採用它：LLM 應用的輸出不固定、又很吃脈絡，每一個企業導入都需要有人在現場把系統做出來、做評估、推動導入。

## 一段話的洞見

> **模型能力成長的速度，比企業吸收的速度快；FDE 就是補這個落差的人。** 這個角色由三個軸組成：**Build**（工程）、**Understand**（領域）、**Land**（落地與導入）。市場正把這三軸拆成不同職稱（FDE、FD AI Engineer、FD PM、Deployment Strategist、FD SME）。官方課程大多在教 *Build*：Anthropic 的 Claude FDE 路徑約 85% 是工具，談落地只有約 100 分鐘。但面試和真實專案考的大多是 *Understand* 和 *Land*：問題拆解、把 evals 當成跟客戶的合約、資安審查、成本、利害關係人的壓力。**多花的力氣要放在這裡。** 選一個軸當主修、第二個軸做到可信，並挑「現場經驗會回流成產品」的公司，不然 FDE 很容易默默變成無法規模化的外包顧問工作。

完整論述（英文）：[docs/insights.md](docs/insights.md)

## 角色家族

三個軸、五種專長。粗箭頭是該角色的主軸，虛線是很重要的第二軸。

```mermaid
flowchart LR
    B(["🛠️ Build 實作"])
    U(["🧭 Understand 理解"])
    L(["🚀 Land 落地"])
    FDE["FDE / FDSE<br/>Palantir「Delta」"]
    AIE["FD AI 工程師<br/>Anthropic / OpenAI FDE"]
    PM["FD PM"]
    ST["Deployment Strategist<br/>Palantir「Echo」"]
    SME["FD 領域專家"]
    B ==> FDE
    B ==> AIE
    U ==> SME
    L ==> ST
    L ==> PM
    L -.-> FDE
    L -.-> AIE
    U -.-> ST
    U -.-> PM
    class B,FDE,AIE eng
    class U,SME dom
    class L,PM,ST dlv
    classDef eng fill:#DCE8F5,stroke:#2C5F8F,stroke-width:2px,color:#1E292D
    classDef ai fill:#E8E0F5,stroke:#6A4C9C,stroke-width:2px,color:#1E292D
    classDef trust fill:#F6DEDE,stroke:#A83636,stroke-width:2px,color:#1E292D
    classDef dlv fill:#D8EFE5,stroke:#1D7356,stroke-width:2px,color:#1E292D
    classDef dom fill:#F6E7CF,stroke:#B5700F,stroke-width:2px,color:#1E292D
```

| 角色 | 主軸 | 負責 | 常見職稱 |
|---|---|---|---|
| **Forward Deployed Engineer（FDE／FDSE）** | Build | 現場技術執行、系統整合、上線強化 | FDE、FDSE（Palantir「Delta」）、Customer Engineer |
| **Forward Deployed AI Engineer** | Build（LLM 專精） | Agents、RAG、evals、prompt／context 工程、成本 | FDE – Applied AI（Anthropic）、FDE（OpenAI）、AI Deployment Engineer |
| **Forward Deployed PM（FDPM）** | Land | 選題、成功指標、把現場需求回饋到 roadmap | Forward Deployed PM、FD AI PM |
| **Deployment Strategist** | Land＋Understand | 「為什麼／做什麼」、導入、高層關係 | Deployment Strategist（Palantir「Echo」）、Technical Deployment Lead（Anthropic） |
| **Forward Deployed SME（領域專家）** | Understand | 領域流程、標準答案標註、eval 評分規準、法規 | Domain Expert、醫療／金融／法務 AI Specialist（職稱不一） |

細節、日常工作與面試形式：[docs/roles.md](docs/roles.md)

## 技能樹

**▶ [開啟互動技能樹](https://osisdie.github.io/fde-atlas/)**（或在本機直接開 `site/index.html`）。共 35 個技能、分 4 層，可以依角色篩選、看前置技能、精選資源，進度會存在你自己的瀏覽器。頁面可切換中英文。

| 層級 | 主題 | 技能範例 |
|---|---|---|
| **T1 基礎** | 會做、會溝通 | Python 與 API、SQL、LLM 基礎、prompt／context 工程、技術寫作、領域知識 |
| **T2 Builder** | 能做出 AI 系統 | Tool use、RAG 與混合檢索、Agents、MCP、企業系統整合、需求探索、問題拆解、資安基礎 |
| **T3 Deployer（FDE）** | 能在客戶端落地 | Evals、上線強化、成本工程、範疇與基準線、試點設計、導入、ROI、法遵 |
| **T4 進階 AI FDE** | 能帶關鍵任務專案 | Ontology／語意層（Palantir 式）、多代理自主度階梯、關鍵任務（政府／離線隔離）部署、現場 → 產品回饋 |

## 學習路徑

六階段路徑，結合 [Anthropic Claude FDE 路徑](docs/curricula.md#anthropic-claude-fde-path)（工具＋落地）與 [Interview Kickstart FDE 課程](docs/curricula.md#interview-kickstart-fde-program)（23 週實作＋面試準備），並補上兩者都沒教的缺口。

1. **基礎**：LLM 能力與限制、Python／API、prompt 與 context 工程
2. **實作**：tool use、RAG、agents、MCP、AI 輔助開發
3. **證明**：evals、可觀測性、安全、成本
4. **落地**：需求探索、範疇、SoW、試點、基準線、導入、ROI
5. **強化**：資安審查、法遵、RBAC、多租戶、交接
6. **進階**：ontology 驅動的 AI（Palantir AIP 式）、自主度階梯、現場 → 產品

每階段的目標、資源與作品集專案：[docs/learning-path.md](docs/learning-path.md)

## 參考課程

| | Anthropic · Claude FDE 路徑 | Interview Kickstart · FDE 課程 |
|---|---|---|
| 取得方式 | Claude Partner Network 成員（多數課程在 Anthropic Academy 也能免費上） | 付費、直播班 |
| 長度 | 約 11 門課、約 9.5 小時，自學 | 23 週，每週約 10–14 小時 |
| 重點 | Claude 平台、Claude Code、MCP、Skills，**加上 2 門落地課** | Agentic AI 工程 → FDE 落地 → 6 週面試準備 |
| 通往 | Claude Certified Developer – Foundations 考試 | 作品集與 capstone（7 個企業專案題目可選） |
| 缺口 | Evals、資安、成本、限時個案面試 | 不綁特定廠商、範圍廣，單一平台的深度較淺 |

完整拆解：[docs/curricula.md](docs/curricula.md)

## 職缺市場快照（2026-11）

- **數量**：求職聚合網站統計約 **1.2k 個 FDE 職缺、約 480 家公司**（2026 年 11 月下旬）。最積極招募的是 OpenAI、Palantir、Databricks、Deloitte、Scale AI。
- **薪資（美國，職缺公告的底薪區間）**：Anthropic $200K–$320K · OpenAI $185K–$300K+ · Scale AI $184K–$293K · Ramp $189K–$330K · Glean $160K–$270K · Palantir FDSE $135K–$200K（另有 RSU）。中位數：底薪約 $185K、總薪酬約 $225K。
- **FD PM**：公告區間 $150K–$255K。**Deployment Strategist**：約 $110K–$190K。
- **給台灣／亞洲讀者**：多數美國 FDE 職缺限美國工作身分；在地機會多半以「AI 解決方案工程師」「AI 導入顧問」等職稱出現。**懂製造、金融、醫療流程又會做 AI 的人（FD SME＋Build）最稀缺**。

來源、注意事項與各角色表格：[docs/jobs-2026-11.md](docs/jobs-2026-11.md) · 面試形式：[docs/interview.md](docs/interview.md)

## Repo 結構

```
fde-atlas/
├── README.md / README.zh-TW.md   # 本頁（EN／繁中）
├── site/index.html               # 互動技能樹（單一檔案、GitHub Pages）
├── docs/
│   ├── learning-path.md          # 六階段路徑＋作品集專案
│   ├── roles.md                  # FDE／FD AI Eng／FDPM／Strategist／SME
│   ├── curricula.md              # Anthropic 路徑 vs Interview Kickstart、缺口分析
│   ├── jobs-2026-11.md           # 市場快照與來源
│   ├── interview.md              # 拆解題、個案、系統設計、行為面試
│   ├── resources.md              # 精選連結
│   └── insights.md               # 完整論述
└── .github/workflows/pages.yml   # 把 site/ 部署到 GitHub Pages
```

## 貢獻

歡迎 PR，特別是新的職缺快照、面試心得、docs 的中文翻譯，以及新的技能節點。請見 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 授權

內容：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · 程式（`site/`、workflows）：MIT。請見 [LICENSE](LICENSE)。

> 本 repo 與 Anthropic、Palantir、Interview Kickstart 及文中任何雇主皆無關係。課程大綱整理自 2026-11-29 當時的公開頁面與第三方文章，之後可能變動。
