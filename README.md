# 提示詞背後：AI 攻擊者的對話外洩，幹活很便宜，回報卻不一定是真的（深度導讀）

對 Microsoft Security Research／Threat Intelligence 文章〈[Behind the prompts: What agentic attackers’ own conversations reveal](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)〉（2026-12-23）的非官方繁體中文深度導讀。

> 本導讀的研究、翻譯、撰稿、查證與圖表由 AI 模型協作完成，不是人類分析，未經人工逐句校稿。

## 線上閱讀與檔案清單

- 導讀首頁：[index.html](index.html)
- 完整繁中譯本：[translation-zh.html](translation-zh.html)
- 導讀主文原始碼：[ms-agentic-attackers-2026.md](ms-agentic-attackers-2026.md)
- LINE 分享文（5 則純文字）：[share_post.md](share_post.md)
- 圖像資產：`images/`
  - `hero-16x9.jpg`（無文字 16:9 社論封面，AI 生成）
  - `og-hero.jpg`（1200×630 分享預覽圖）
  - `orig-ms-image-39.webp`（Microsoft 原文 Figure 1）
  - `orig-ms-image-38.webp`（Microsoft 原文 Figure 2）
  - `fig-dsh-coordinator-zh.svg`／`-mobile.svg`
  - `fig-misalignment-100-zh.svg`／`-mobile.svg`
  - `fig-verify-loop-zh.svg`／`-mobile.svg`
  - `fig-cost-cache-zh.svg`／`-mobile.svg`
  - `fig-double-exposure-zh.svg`／`-mobile.svg`
  - `fig-legitimate-identity-zh.svg`／`-mobile.svg`

## 內容亮點

- 隔離五大案件（A–E），避免把 `$30`、`1+14` 與 `1,925 萬筆` 誤串成同一事件。
- 內建高對比互動探索器「這句話有多可信？」（12 條核心主張 × 5 種證據標籤 × 案例隔離 × 四種角色篩選）。
- 針對 **SOC 藍隊分析師、紅隊／滲透測試者、CISO 主管、一般軟體／AI 工程師** 提供「明天能做的檢查題」。
- 套用簡報檢核準則：三數字鉤子、思維轉變對照、關鍵名詞雙層解讀、公開版還缺的五塊關鍵證據、廠商建議與中立控制分離。
- 獨立章節區分「直接回應 12/23 原文的媒體（含 iThome 181673）」與「發布前 7 份平行對照研究」。

## 模型分工

- 主控 AI：來源擷取、全譯文撰寫、導讀統整、動態 SVG 與互動元件實作、雙總編意見整合、HTML 建置與驗收發布。
- 外部查證（Codex 高推理）：Alibaba Cloud DeepSeek V4.1 Flash 定價反推、Satya Nadella 與四篇 Microsoft 前期文章核實、全球與繁中媒體及平行研究檢索、事實查核覆核。
- 風格與架構（Claude Opus）：`security-spec` 藍青配色方案、五案隔離、五種證據標籤與互動探索器設計建議。
- 總編輯審查（Claude Sonnet）：AI 味潤稿、聲明一致性與手機直屏標題優化。
- 封面插畫（image-generator）：無文字 16:9 Hero 封面圖。

## 原始來源

- Microsoft Security Blog（2026-12-23）：https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/
