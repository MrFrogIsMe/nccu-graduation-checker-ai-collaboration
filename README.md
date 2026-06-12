# 🎓 政大 NCCU 畢業學分檢核與追蹤系統 — AI 協作開發歷程與實踐 Repo

這是一個展示 **「如何透過 AI Agent 協作，從零到有進行資料庫系統重構、測試驅動開發 (TDD) 與雙層效能壓力測試」** 的完整軟體工程實踐 Repository。

本專案「政大 NCCU 畢業學分檢核與追蹤系統」為國立政治大學資訊科學系（112 學年度入學）學生的畢業學分追蹤與檢核工具。我們與 AI 智慧代理（Hermes Agent / Claude）緊密協作，不僅完成了系統的高效能後端開發，更建立了業界標準的 TDD 測試套件與全面的壓力測試管線。

---

## 📂 Repository 目錄導覽

本 Repo 完整收錄了我們與 AI 協作的設計結晶、自動化測試程式碼、效能測試腳本與詳細的技術報告：

```text
.
├── README.md                          # 本 Repo 首頁（導覽與概覽）
├── AI_COLLABORATION_LOG.md            # ⭐ 核心：AI 協作開發歷程與實踐報告（呈給老師的重點）
│
├── docs/                              # 系統設計與測試報告
│   ├── overview.md                    # 系統架構與需求規劃說明書
│   ├── API_SPEC.md                    # 系統後端 API 規格說明書（RESTful API）
│   └── load_testing_report.md         # 雙層效能壓力測試報告（K6 Web 壓測 & DB pgbench 壓測）
│
└── code_artifacts/                    # 與 AI 協作產出的核心程式碼與腳本成果
    ├── db/
    │   └── 00-init.sql                # 4-Table 重構後的資料庫 schema (PostgreSQL)
    │
    ├── tests/                         # TDD 開發的 pytest 測試套件（含 67 個測試案例）
    │   ├── test_importer.py           # JSON 檔案解析與欄位映射單元測試
    │   └── test_graduation_integration.py # 7 大學生修課極端情境之 PostgreSQL 整合測試
    │
    ├── k6/                            # 第一層：K6 應用層 5 大情境壓測腳本
    │   ├── baseline.js / browse.js / load.js / spike.js / stress.js
    │   └── README.md                  # K6 執行說明與解讀指南
    │
    └── pgbench/                       # 第二層：PostgreSQL 隔離 DB 層壓測套件
        ├── q_simple.sql / q_student_check.sql / q_dashboard.sql / q_token.sql
        ├── run_pgbench.sh             # pgbench 四大模式自動化執行腳本
        └── README.md                  # pgbench 壓測設計與用法說明
```

---

## 💡 AI 協作開發的核心價值與收穫

本專案的開發過程並非單純地由 AI 產生程式碼，而是採用了 **「AI 代理人工作流（Agentic Workflow）」** 與 **「SDD-TDD（架構驅動與測試驅動開發）」** 的人機協作模式：

1. **AI 擔任多重專業角色**：
   * 🏛️ **系統架構師**：主導資料庫重構，提出「規則 JSON 化、主表極簡化」的架構，解決高耦合瓶頸。
   * 💻 **資深後端工程師**：負責 FastAPI 邏輯優化與 7+ 個隱藏安全性、邏輯 Bugs 的排查與修復。
   * 🧪 **QA 測試專家**：秉持 TDD 原則先寫測試後改程式碼，建立 67 個覆蓋極端法律與修課規則的自動化測試。
   * 📊 **SRE 效能測試專家**：編寫 K6 及 pgbench 腳本，透過 Web 與 DB 雙層壓測精準診斷系統物理瓶頸。

2. **人機雙向對等協作**：
   * **開發者擔任「導航員、決策者與驗證者」**：負責拍板重大架構、決定壓測情境，並在遭遇 WSL Git 分叉、Redis token cache 引入等突發狀況時，引導 AI 調整方向。
   * **AI 擔任「高效執行與深度診斷者」**：負責快速撰寫樣板程式碼、進行百萬級別的資料流計算、並撰寫極具學術與業界深度的效能報告。

> 📥 **誠摯邀請您閱讀 [AI_COLLABORATION_LOG.md](./AI_COLLABORATION_LOG.md)**，裡面記錄了每一次與 AI 開發對話的「幕後故事」、決策交鋒與技術細節，這是一份能讓您深刻感受「現代 AI 軟體工程實踐」的協作紀錄。
