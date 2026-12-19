---
name: graham-value-investing
description: "Knowledge base from \"The Intelligent Investor\" (Revised Edition) by Benjamin Graham, with commentary by Jason Zweig and preface/appendix by Warren E. Buffett. Use when applying Graham's value investing frameworks (Margin of Safety, Mr. Market, Defensive vs. Enterprising Investor, quantitative stock screening, security analysis, earnings quality audit), studying the book, or referencing its concepts."
---

<!-- argument-hint: [topic, framework name, or chapter number] -->

# The Intelligent Investor（聰明的投資者）
**Author**: Benjamin Graham（現代評論：Jason Zweig；序言及附錄：Warren E. Buffett） | **Pages**: ~641 | **Chapters**: 22（導論＋第 1–20 章＋後記與附錄） | **Generated**: 2026-12-19

## How to Use This Skill

- **無參數調用** — 載入以下核心價值投資框架與思維模型作即時決策參考
- **指定主題** — 查詢 `Margin of Safety`、`Mr. Market`、`Net-Net`、`Defensive`、`Owner Earnings` 等索引主題，自動讀取對應章節檔
- **指定章節** — 直接要求 `ch08`、`ch14`、`ch20` 等，載入完整 Study-Depth 章節框架與實戰案例
- **瀏覽全書** — 查詢「有哪些章節」以檢視完整目錄與支援檔案

當問題涉及以下核心框架以外的細節（例如特定公司對比案例、債券保障倍數表、可換股債券或管理層代理投票檢查清單），先讀取對應的 `chapters/ch<NN>-*.md` 再作分析。

---

## Core Frameworks & Mental Models

### 1. 投資與投機的嚴格界線（Investment vs. Speculation）
- **經典定義**：*「An investment operation is one which, upon thorough analysis promises safety of principal and an adequate return. Operations not meeting these requirements are speculative.」*（Ch 1）
- **實戰規則**：未經深入基本面分析、無法保障本金安全、或依賴他人以更高價接盤的操作，一律歸類為投機。若忍不住想投機，必須設立獨立的「Mad Money」帳戶，資金嚴格上限為總投資組合的 **10%**，絕不與核心投資組合混用。
- **性格勝於智商**：投資的「聰明」屬於性格特質（耐心、紀律、獨立思考），而非高 IQ（Preface, Ch 8）。

### 2. 安全邊際（Margin of Safety）— 投資的核心基石
- **核心原則**：買入價必須遠低於保守估算的內在價值（Intrinsic Value）或盈利能力價值（Earning Power Value），使投資者在無需準確預測未來的前提下，仍能承受判斷失誤與宏觀逆風（Ch 20）。
- **風險與回報倒置（Value Investing Inversion）**：在價值投資中，價格越低（例如以 40 仙買入 1 元資產，對比以 60 仙買入），**潛在風險更低，同時潛在回報更高**（Appendix 1）。
- **配合分散投資（Diversification）**：安全邊際只能保證「盈利機會大於虧損機會」，而非單一標的零失誤；必須透過適度分散（Defensive 投資者 10–30 隻股票）令大數法則站在自己一方（Ch 5, Ch 20）。

### 3. 市場先生（Mr. Market）與情緒紀律
- **思維模型**：將股市視為患有躁鬱症的商業合夥人 Mr. Market，每日報價買賣你的持股。當他極度樂觀開出天價時，可以賣給他；當他極度恐慌開出賤價時，可以向他買入；其餘時間大可置之不理（Ch 8）。
- **定價（Pricing）而非擇時（Timing）**：永遠不要試圖預測大市升跌（Timing）；只在報價低於企業內在價值時買入，或報價遠超內在價值時賣出（Pricing）。
- **鐵律**：*「Never buy a stock immediately after a substantial rise or sell one immediately after a substantial drop.」*（Ch 8）

### 4. 防禦型（Defensive）vs 進取型（Enterprising）投資者二分法
- **無中間地帶（No Middle Ground）**：回報取決於投入的「聰明努力（Intelligent Effort）」，而非承受的風險。投資者必須明確選擇其一，切忌半途而廢（Ch 4, Ch 7）：
  - **Defensive Investor（防禦型）**：追求省心、避免重大失誤。核心配置為 **25%–75% 股債區間**（預設 50/50 機械式每半年再平衡），並配合 Dollar-Cost Averaging 及低成本指數基金（Zweig 建議核心 90% 指數＋最多 10% 嚴選個股）（Ch 4, Ch 5, Ch 14）。
  - **Enterprising Investor（進取型）**：願意投入全職級別的研究時間與專業判斷，專注三大高勝率領域：(1) 相對冷門的大型企業（Relatively Unpopular Large Companies）、(2) 深度折讓股（Bargain Issues / Net-Net 股，價格低於 NCAV 三分之二）、(3) 特殊情況（Special Situations / Workouts）（Ch 7, Ch 15）。

### 5. 量化選股保護網（Protection over Prediction）
Graham 強調以**定量保護（Quantitative Protection）**取代難以驗證的定性預測（Qualitative Prediction）：
- **Defensive 7 大準則（Ch 14）**：足夠規模（原版工業營收 ≥ \$100M；Zweig 現代版市值 ≥ \$2B）、強健財務（Current Ratio ≥ 2.0，長期債務 ≤ Net Current Assets）、10 年連續正盈利、20 年不間斷派息、10 年盈利增長 ≥ 1/3（以首尾 3 年平均計算）、溫和 P/E（≤ 15× 過去 3 年平均盈利）、溫和 P/B（≤ 1.5× 賬面值，或 **Graham Number：`P/E × P/B ≤ 22.5`**）。
- **Enterprising 6 大準則（Ch 15）**：Current Ratio ≥ 1.5 且債務 ≤ 110% NCA、過去 5 年無虧損、有現行派息、最近一年盈利高於 5 年前、股價 < 120% Net Tangible Assets、P/E 處於低倍數（≤ 9–10×）。

### 6. 證券分析與盈利質素審計（Security Analysis & Earnings Audit）
- **Graham 估值參考公式（Ch 11）**：`Value = Current (Normal) Earnings × (8.5 + 2g)`（`g` 為預期未來 7–10 年年均增長率；只作上限警示，切忌盲目套用高增長假設）。
- **Owner Earnings（Zweig / Buffett，Ch 11）**：`Net Income + D&A − Maintenance CapEx − Stock Options / Nonrecurring / Pension Gains`，並檢視 **ROIC = Owner Earnings ÷ Invested Capital**（≥ 10% 具吸引力，Ch 15）。
- **閱讀財報鐵律（Ch 12）**：永不輕信單一年度盈利（應看 7–10 年平均）；**由後向前讀（Read Backwards）**，優先審查附註（Footnotes）中的危險信號（如 *capitalized, deferred, restructuring, pro forma*）、連續併購（Serial Acquirers）、庫存計價變更與攤薄效應。

### 7. 商業化投資四大原則（Four Businesslike Principles，Ch 20）
1. **Know what you are doing — know your business**：把買股票當成收購企業，而非交易代號。
2. **Do not let anyone else run your business**：除非能嚴密監督或有充分理由完全信任其誠信與能力，否則勿假手於人。
3. **Do not enter upon an operation unless a reliable calculation shows a fair chance to yield a reasonable profit**：以算術而非樂觀情緒作決策，避開「贏有限、輸無限」的賭局。
4. **Have the courage of your knowledge and experience**：*「You are neither right nor wrong because the crowd disagrees with you. You are right because your data and reasoning are right.」*

---

## Chapter Index

| # | 標題 | 核心框架與關鍵主題 |
|---|------|--------------------|
| [ch00](chapters/ch00-preface-and-introduction.md) | Preface & Introduction（序言與導論） | 5 Core Graham Principles、Dollar-Cost Averaging、Growth Industry Paradox |
| [ch01](chapters/ch01-investment-vs-speculation.md) | Investment vs. Speculation（投資與投機） | Investment Definition、Mad Money 10% Rule、Graham's Law |
| [ch02](chapters/ch02-investor-and-inflation.md) | The Investor and Inflation（投資者與通脹） | Compromise Policy、Money Illusion、TIPS & REITs |
| [ch03](chapters/ch03-century-of-stock-market-history.md) | A Century of Stock-Market History（百年股市歷史） | Rule of Opposites、Shiller CAPE、3 Return Drivers |
| [ch04](chapters/ch04-defensive-portfolio-policy.md) | Defensive Portfolio Policy（防禦型組合政策） | 25%–75% / 50–50 Rebalancing、Bond Selection、Intelligent Effort |
| [ch05](chapters/ch05-defensive-common-stocks.md) | Defensive Common Stocks（防禦型普通股） | 4 Defensive Stock Rules、Risk Definition、Autopilot Index Core |
| [ch06](chapters/ch06-enterprising-negative-approach.md) | Enterprising: Negative Approach（進取型：避雷準則） | What to Avoid at Full Price、IPO Trap、Trading Cost Drag |
| [ch07](chapters/ch07-enterprising-positive-side.md) | Enterprising: Positive Side（進取型：三大戰場） | Unpopular Large Caps、Bargain / Net-Net Issues、Special Situations |
| [ch08](chapters/ch08-market-fluctuations.md) | Market Fluctuations（市場波動） | Mr. Market Parable、Timing vs. Pricing、Investment Owner's Contract |
| [ch09](chapters/ch09-investment-funds.md) | Investing in Investment Funds（基金投資） | Index Fund Default、5 Winning Fund Traits、Expense Caps |
| [ch10](chapters/ch10-investor-and-advisers.md) | The Investor and His Advisers（投資者與顧問） | Trust Then Verify、Form ADV Audit、Investment Policy Statement (IPS) |
| [ch11](chapters/ch11-security-analysis-lay-investor.md) | Security Analysis for the Lay Investor（證券分析） | Fixed-Charge Coverage、Graham Growth Formula、Owner Earnings |
| [ch12](chapters/ch12-per-share-earnings.md) | Per-Share Earnings（每股盈利陷阱） | Multi-Year Earnings Average、Read Backwards、Accounting Booby Traps |
| [ch13](chapters/ch13-four-listed-companies.md) | Four Listed Companies（四間上市公司對比） | 6-Factor Comparison Matrix、Value vs. Glamour、Stock Split Fallacy |
| [ch14](chapters/ch14-stock-selection-defensive.md) | Stock Selection: Defensive（防禦型選股） | 7 Quantitative Criteria、Graham Number (22.5)、Protection vs. Prediction |
| [ch15](chapters/ch15-stock-selection-enterprising.md) | Stock Selection: Enterprising（進取型選股） | 6 Quantitative Criteria、NCAV / Net-Net、ROIC & Sum-of-the-Parts |
| [ch16](chapters/ch16-convertibles-and-warrants.md) | Convertibles and Warrants（可換股債券與認股證） | Never Convert Rule、Warrant Dilution Adjustment、Complex Securities |
| [ch17](chapters/ch17-four-instructive-case-histories.md) | Four Instructive Case Histories（四大經典教訓） | Debt-Fueled Serial Acquirers、Accounting Gimmicks、IPO Mania |
| [ch18](chapters/ch18-eight-pairs-of-companies.md) | Eight Pairs of Companies（八對企業對比） | Good Company ≠ Good Stock Price、Valuation Asymmetry |
| [ch19](chapters/ch19-shareholders-managements-dividends.md) | Shareholders, Managements & Dividends（股東與管理層） | Two Owner Questions、Proxy Voting、Buyback & Option Dilution Audit |
| [ch20](chapters/ch20-margin-of-safety.md) | Margin of Safety（安全邊際） | Margin of Safety、4 Businesslike Principles、Loss Asymmetry |
| [ch21](chapters/ch21-postscript-and-appendixes.md) | Postscript & Appendixes（後記與附錄） | GEICO Case、Superinvestors of Graham-and-Doddsville、U-Shaped Risk Curve |

---

## Topic Index

- **Accounting Red Flags / Pro Forma** → ch12, ch17
- **Asset Allocation (25–75 / 50–50 Rebalancing)** → ch02, ch04
- **Bargain Issues / Net-Net (NCAV)** → ch07, ch15
- **Bonds & Fixed-Charge Coverage** → ch04, ch06, ch11
- **Buybacks & Stock Option Dilution** → ch11, ch19
- **CAPE / Market Valuation Cycles** → ch03
- **Convertibles & Warrants** → ch16
- **Defensive Investor (7 Criteria)** → ch04, ch05, ch14
- **Dividend Policy & Management Governance** → ch05, ch19
- **Dollar-Cost Averaging (DCA)** → ch00, ch05
- **Enterprising Investor (6 Criteria & 3 Fields)** → ch06, ch07, ch15
- **Financial Advisers & IPS** → ch10
- **Graham Growth Formula (`8.5 + 2g`)** → ch11
- **Graham Number (`P/E × P/B ≤ 22.5`)** → ch14
- **Index Funds vs. Active Funds** → ch05, ch09
- **Inflation, TIPS & REITs** → ch02
- **Investment vs. Speculation / Mad Money** → ch01
- **IPOs / New Issues** → ch06, ch17
- **Margin of Safety** → ch20, ch21
- **Mr. Market & Behavioral Finance** → ch08
- **Owner Earnings & ROIC** → ch11, ch15
- **Risk (Permanent Loss vs. Volatility)** → ch05, ch20, ch21
- **Special Situations / Workouts** → ch07, ch15
- **Superinvestors of Graham-and-Doddsville** → ch21

## Supporting Files

- [glossary.md](glossary.md) — 全書核心財經術語、指標與公式詞彙表
- [patterns.md](patterns.md) — 實戰投資模式、分析技巧與反模式（Anti-Patterns）
- [cheatsheet.md](cheatsheet.md) — 一頁式決策速查表（選股門檻、決策樹、權衡矩陣與危險信號）

---

## Scope & Limits

本 Skill 嚴格涵蓋《The Intelligent Investor》（Revised Edition, 2003）全書正文、Jason Zweig 評論及 Warren Buffett 序言與附錄所提煉之框架與準則。進行即時市場數據抓取、回測或港美股個股最新財報分析時，請結合專案內其他工具或 `investment-research-team` 技能協作使用。
