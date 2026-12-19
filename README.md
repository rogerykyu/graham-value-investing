# graham-value-investing — 《The Intelligent Investor》價值投資 Agent Skill

本專案是透過 [book-to-skill](https://github.com/virgiliojr94/book-to-skill) 從 Benjamin Graham 著作 ***The Intelligent Investor*（Revised Edition, 2003，附 Jason Zweig 現代評論及 Warren E. Buffett 序言與附錄）**提煉而成的結構化 Agent Skill。所有內容均以香港繁體中文綜合整理為框架、量化篩選準則、思維模型與實戰案例重構，**並非原書原文複製**。

## 安裝方式（任何支援 Agent Skills 的主機）

```bash
npx skills add https://github.com/rogerykyu/graham-value-investing --skill graham-value-investing
```

## 檔案結構

- `SKILL.md` — 核心框架入口、思維模型、章節索引與主題索引
- `chapters/` — 22 份 Study-Depth 章節框架檔（`ch00` 序言與導論、`ch01`–`ch20` 全書 20 章、`ch21` 後記與 7 篇附錄）
- `glossary.md` — 全書核心財經術語與公式詞彙表
- `patterns.md` — 實戰投資模式與反模式（Anti-Patterns）
- `cheatsheet.md` — 一頁式決策樹、選股門檻與危險信號速查表
- `provenance.json` — 來源檔案雜湊與生成紀錄
