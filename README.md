# 以AI代理構建歷史資料數據：通用手冊
# Building Datasets from Historical Records with AI Agents: A General Playbook

**中文**

本手冊是給研究者與AI代理共同使用的工作規範：如何用AI代理把印刷名冊、職員錄、電話簿、檔案影像、網頁存檔等歷史資料，轉成可分析的「個人×時間」面板資料，並把錯誤控制在可檢查的範圍內。

全書分九個階段（清點與擷取、轉錄、獨立的第二次轉錄、差異裁定、正規化與個人配對、跨時點追蹤與外部核實、事件定義與全面檢查、面板構建、報告的自動生成）。每一階段都列出：
- 作業與難處
- 對應的失敗類型
- 預防規則與自動檢查
- 何時必須交由人判斷（人工確認）

附錄收錄給代理的指示範本、自動檢查的Python範本與看門狗（watchdog）範本。

**English**

A working protocol for researchers and AI agents. It covers how to turn historical records into analysable person-by-time panels, and how to keep the errors checkable. The records include printed registers, staff lists, telephone directories, archival images and web archives.

The playbook has nine stages:
1. Source inventory and capture
2. Transcription
3. Independent second transcription
4. Adjudication
5. Normalisation and entity resolution
6. Tracing over time and external verification
7. Event definitions and audits
8. Panel construction
9. Generating reports

Each stage lists:
- the task and why it is difficult
- the failure modes
- prevention rules and automated checks
- when the human must decide (human checks)

The appendices give prompt templates, Python check templates and a watchdog template.

## 檔案 / Files

| 檔案 File | 內容 Content |
|---|---|
| [01_通用手冊_Generic_Playbook.md](01_通用手冊_Generic_Playbook.md) | 手冊本文（中英對照）/ Full text, Chinese–English |
| [01_通用手冊_Generic_Playbook.docx](01_通用手冊_Generic_Playbook.docx) | 同內容的Word版 / Same content as a Word document |

## 版本 / Version

1.1 (2026-12-07)：各階段加入「人工確認」；轉錄與差異裁定的預防規則補充。
Added "human checks" to each stage; extended prevention rules for transcription and adjudication.

手冊中提到的「事例篇」（具體研究的應用例）不包含在本儲存庫。
The case study mentioned in the playbook is not included in this repository.
