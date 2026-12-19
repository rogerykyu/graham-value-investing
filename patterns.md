# Patterns & Anti-Patterns — 《The Intelligent Investor》實戰模式庫

## 1. 50/50 Mechanical Rebalancing（股債機械式再平衡）
**When to use**：防禦型投資者（Defensive Investor）建構核心資產配置，希望在毋須預測大市的情況下自然做到「高沽低買」。
**How**：
1. 初始設定股債比例為 50% 股票 / 50% 債券（依個人財務與風險狀況可調整至 25%–75% 區間內，但兩者均不可低於 25%）。
2. 每半年（Zweig 建議固定於每年 1 月 1 日及 7 月 1 日）檢視一次比例，或當比例偏離超過 5%（如升至 55/45）時觸發調整。
3. 沽出超配資產並買入低配資產，恢復目標比例；亦可利用新投入資金或派息優先補倉低配資產以減少交易稅費。
**Trade-offs**：在單邊大牛市中會跑輸 100% 股票配置；換來的是股災時有充足債券彈藥低吸，大幅降低情緒崩潰及被迫止蝕風險（Ch 4）。

## 2. Dollar-Cost Averaging + Autopilot Index Core（平均成本法＋自動指數核心）
**When to use**：缺乏專業研究時間或不想承擔個股選錯風險的投資者（Zweig 建議佔總股票配置 90%）。
**How**：
1. 選定超低費用率（Expense Ratio ≤ 0.20%）的全市場指數基金（如 Total Stock Market Index Fund、Total International Index Fund 及 Total Bond Market Index Fund）。
2. 設定每月固定日期自動扣款買入固定金額，無視市場新聞與短期升跌。
3. 若仍希望練習個股分析，僅撥出不超過 10% 的資金作衛星持股。
**Trade-offs**：無法獲得跑贏大市的「十倍股」暴利，但幾乎鎖定長期跑贏絕大多數主動基金及散戶（Ch 0, Ch 5, Ch 9, Ch 14）。

## 3. Defensive 7-Factor Quantitative Screen（防禦型七大定量篩選）
**When to use**：防禦型投資者希望直接持有 10–30 隻藍籌股而非僅買指數基金時。
**How**：嚴格逐項檢核，缺一不可：
1. 足夠規模（現代標準市值 ≥ \$2B）；
2. 強健財務（工業股 Current Ratio ≥ 2.0 且長期負債 ≤ Net Current Assets；公用股債務 ≤ 2× 股東權益）；
3. 過去 10 年每年均錄得正盈利；
4. 至少連續 20 年不間斷派息；
5. 10 年每股盈利累計增長 ≥ 1/3（以首 3 年與尾 3 年平均比較；Zweig 建議 ≥ 50%）；
6. 市盈率 ≤ 15× 過去 3 年平均盈利；
7. 市賬率 ≤ 1.5×，或滿足 Graham Number：`P/E × P/B ≤ 22.5`。
**Trade-offs**：在牛市尾聲符合全部條件的股票會極度稀少，可能導致長期持有大量現金；但這正是該機制防止在高位接火棒的設計本意（Ch 14）。

## 4. Enterprising Bargain & Net-Net Hunting（進取型深度折讓與 Net-Net 篩選）
**When to use**：進取型投資者具備完整財報分析能力，於市場恐慌、行業寒冬或小型冷門股中發掘極高安全邊際標的。
**How**：
1. 篩選 52 週新低、低 P/E（≤ 9–10×）或市價低於 120% Net Tangible Assets 的公司，並套用 Enterprising 6 大準則（Current Ratio ≥ 1.5、負債 ≤ 110% NCA、5 年無虧損、有派息、近一年盈利高於 5 年前）。
2. 進階尋找 Net-Net 股：計算 `NCAV = Current Assets − Total Liabilities − Preferred Stock`，目標以 ≤ 2/3 NCAV 買入。
3. 透過一籃子分散買入（20–30 隻）對沖個別公司真的走向倒閉的尾部風險。
**Trade-offs**：單一 Net-Net 公司往往基本面看似醜陋甚至令人不安，需極強逆向心理素質與分散紀律；且在現代高流動性牛市中標的數量極少（Ch 7, Ch 15）。

## 5. Read Backwards & Owner Earnings Audit（由後向前讀財報＋股東盈餘審計）
**When to use**：在買入任何個別公司股票前，驗證賬面盈利是否含水份或存在隱藏地雷。
**How**：
1. 連續下載並比較過去 5–10 年的 10-K 年報與 Proxy Statement（委託書）。
2. **由後向前讀**：先檢查附註（Footnotes）中是否頻繁出現 *capitalized、deferred、restructuring、pro forma、change in accounting* 等字眼，並核對表外負債、退休金預期回報假設及期權攤薄（> 3% 年攤薄屬警號）。
3. 計算真實 **Owner Earnings**（`Net Income + D&A − Maintenance CapEx − Options/Nonrecurring`）與 **ROIC**（≥ 10%），對比管理層公佈的調整後 EPS。
4. 查核高層 Form 4 內幕買賣紀錄及高管薪酬是否與真實股東回報掛鈎。
**Trade-offs**：耗時較長，會過濾掉大量表面增速亮麗的熱門股，但能避開 WorldCom、Enron、Tyco 與 Penn Central 級別的毀滅性災難（Ch 11, Ch 12, Ch 17, Ch 19）。

## 6. Two-Part Appraisal & Mr. Market Pricing（兩段式估值與定價交易）
**When to use**：評估企業內在價值並決定買賣時機。
**How**：
1. **過去表現基準值**：先基於過去 7–10 年平均盈利能力與資產負債表穩健度計算保守基準價值。
2. **未來修正係數**：審慎評估行業護城河（Moat）與長期競爭格局變化，對基準值作適度上下修正（切忌外推過去高增長率）。
3. 僅當 Mr. Market 的報價較保守內在價值提供顯著安全邊際（例如折讓 30%–50%）時分批買入；當市場情緒狂熱推升至遠超內在價值時逐步減持。
**Trade-offs**：經常在升勢啟動前買入（短期帳面浮虧）及在泡沫見頂前賣出（錯過最後一段瘋狂升幅），考驗長期紀律（Ch 8, Ch 11, Ch 20）。

---

## 核心反模式（Anti-Patterns — 必須規避）

- **Glamour Growth Overpaying（高價追捧明星增長股）**：即使看準高速增長行業（如 1950 年代航空業或 1999 年科網股），以 > 20–25× 盈利買入會透支未來多年回報，一旦增速稍遜便遭戴維斯雙殺（Ch 0, Ch 7, Ch 13, Ch 18）。
- **Buying IPOs in Bull Markets（牛市認購新股）**：IPO 幾乎總在市況最熾熱、發行人與投行最有利時定價，散戶缺乏歷史數據與安全邊際（Ch 6, Ch 17）。
- **Confusing Good Company with Good Stock（混淆好公司與好股票）**：任何優質企業在錯誤價格下都是糟糕投資；「沒有所謂好股票，只有好股價」（Ch 18）。
- **Chasing Past Fund Performance（追買去年冠軍基金）**：明星基金常因規模膨脹（Asset Elephantiasis）、經理離職與費用上升而迅速均值回歸（Ch 9）。
- **Frequent Trading & Market Timing（頻繁交易與預測大市）**：高換手率導致佣金、買賣差價與稅負蠶食複利，Barber & Odean 研究證實交易越頻密回報越差（Ch 6, Ch 8）。
- **Ignoring Single-Year Distortion & Pro Forma Flim-Flam（輕信單年業績與備考盈利）**：以一年盈利外推未來或接受管理層自創的調整後盈利，極易墮入會計美化陷阱（Ch 12）。
- **Hybrid Half-Measures（在防禦與進取之間搖擺）**：既無進取型所需的專業時間與紀律，又不安於防禦型的指數／藍籌策略，最終往往承擔高風險卻賺取低於平均的回報（Ch 4, Ch 7）。
