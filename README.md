# Project JARVIS

> Local AI Assistant & AI Agent-assisted Software Development

![Version](https://img.shields.io/badge/Version-0.3.0-blue)
![Tests](https://img.shields.io/badge/Tests-103%20Passed-brightgreen)
![Python](https://img.shields.io/badge/Python-3.11+-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

## 01｜專案介紹 Project Overview

Project JARVIS 是一項以本地大型語言模型
（Local LLM）為核心的個人 AI 助理開發專案。

專案目標是建立一套具備持久身分、記憶管理、
模型路由、資源感知及安全控制能力的 AI 系統，
並逐步探索個人化 AI 助理與自動化應用的可能性。

本專案採用 AI Agent 協作開發模式，
由開發者負責需求定義、功能規劃、技術決策、
人工審核及驗收，透過 AI 輔助程式實作、
問題排查、測試與文件維護。

## 02｜開發動機 Motivation

隨著大型語言模型與 AI Agent 技術的發展，
我希望不只是使用現有的 AI 工具，
而是進一步理解 AI 如何與軟體系統、
本地硬體及資料管理機制整合。

Project JARVIS 的核心設計理念：

- Local-first：優先使用本地模型與運算資源
- Privacy-first：重視資料隱私及使用者控制權
- Human-in-the-loop：保留人工審核與授權
- Modular Design：透過模組化架構持續擴充
- Test-driven Validation：以測試與驗收確認成果

## 03｜核心功能 Core Features

| 模組 | 功能 |
| --- | --- |
| AI Chat | Ollama 串流對話、多輪上下文、思考模式 |
| Model Router | 模型選擇、隱私判斷與預算控制 |
| Memory System | 六類記憶、查詢、編輯與持久化 |
| Identity | 持久身分與運作狀態管理 |
| System Monitor | CPU、RAM、GPU、VRAM、磁碟監控 |
| Resource Manager | Normal、Gaming、Idle 運作模式 |
| Security | 權限驗證、取消生成及緊急停止 |
| Backup & Recovery | 資料快照、版本遷移及復原 |
| Web Dashboard | 繁體中文本機 Web 管理介面 |

## 04｜系統架構 System Architecture

系統採用模組化單體架構（Modular Monolith）。
CLI 與 Web Dashboard 共用核心服務、
權限管理、資料庫及模型整合機制。

```mermaid
flowchart TD
    U[User] --> WEB[Web Dashboard]
    U --> CLI[CLI Interface]

    WEB --> AUTH[Web Request Validation]
    AUTH --> CORE[Core Service]
    CLI --> CORE

    CORE --> SEC[Policy and Security]
    SEC --> AI[AI Engine]
    SEC --> MEM[Memory and Identity]
    SEC --> RES[Resource Manager]
    SEC --> BK[Backup and Recovery]

    AI --> ROUTER[Model Router]
    ROUTER --> BUDGET[Budget Manager]
    BUDGET --> OLLAMA[Ollama Local LLM]
    BUDGET --> MOCK[Mock Provider]

    MEM --> DB[(SQLite)]
    RES --> SYS[Linux System Metrics]
    RES --> GPU[NVIDIA GPU Metrics]
    BK --> SNAP[JSON Snapshots]

    CORE --> LOG[Audit Logs]
```

## 05｜技術堆疊 Tech Stack

| Category | Technology |
| --- | --- |
| Programming Language | Python 3.11+ |
| AI Runtime | Ollama |
| AI Architecture | Local LLM / Model Router |
| Database | SQLite |
| Frontend | HTML / CSS / JavaScript |
| Backend | Python Standard Library |
| Environment | Windows 11 / WSL2 / Linux |
| Version Control | Git / GitHub |
| Testing | unittest / Playwright |
| Development | AI Agent-assisted Workflow |

## 06｜AI 協作開發流程

本專案探索如何透過 AI Agent 協助完成
具備明確需求、版本管理及驗收標準的軟體開發。

```mermaid
flowchart TD
    A[需求定義] --> B[架構與任務規劃]
    B --> C[AI Agent 輔助實作]
    C --> D[自動化測試]
    D --> E[人工審核]
    E --> F{是否符合需求}
    F -->|否| B
    F -->|是| G[版本整合與實機驗收]
    G --> H[下一階段規劃]
```

開發者主要負責：

- 定義專案目標與功能需求
- 規劃系統架構及開發優先順序
- 設定安全限制與驗收標準
- 審核 AI 生成結果及測試報告
- 進行實機操作、問題回報與迭代修正

## 07｜版本演進 Development History

| Version | Milestone |
| --- | --- |
| V0.1.0 | 離線 CLI、身分、記憶及備份基礎 |
| V0.1.1 | 模型路由、預算控制、資源管理 |
| V0.2.0 | Ollama 本地模型與多輪串流對話 |
| V0.3.0 | Web 管理介面、系統監控及安全整合 |

## 08｜測試與驗證 Testing

V0.3.0 開發候選版本：

- 103 項自動化測試通過
- Chromium 六頁介面互動驗收
- 四種視窗尺寸驗收
- 合成舊版本資料升級驗證
- 本機 Web 服務啟停驗證

目前雲端測試使用隔離資料及模擬 Ollama。
真實模型、GPU、Windows / WSL2 整合及
長時間運作仍待本機實機驗收。

V0.3.0 目前為開發候選版本，尚未正式發布。

## 09｜未來規劃 Roadmap

- [x] 本地 AI 模型整合
- [x] 持久身分與記憶管理
- [x] 模型路由及資源監控
- [x] Web 管理介面
- [ ] 完整本機實機驗收
- [ ] AI Agent 任務自動化
- [ ] 語音與多模態互動
- [ ] 可擴充的工具與技能整合

## 10｜關於本 Repository

本 Repository 為 Project JARVIS 的公開作品展示頁，
用於記錄專案設計、技術架構與開發成果。

核心原始碼及私人運作資料不對外公開。

Project JARVIS — Personal AI Research & Development
