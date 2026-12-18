<div align="center">

# Hey, I'm Aidan 👋

**Data engineer · chess player · engineer who's also doing an MBA**

I build the pipelines that turn messy raw data into tables people can trust.

[![Website](https://img.shields.io/badge/aidanmathew.github.io-111?style=for-the-badge&logo=githubpages&logoColor=white)](https://aidanmathew.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aidan-mathew)

</div>

---

```sql
-- the quickest way to get to know me
SELECT *
FROM   gold.people
WHERE  name = 'Aidan Mathew';
```

| role | team | stack | currently |
|---|---|---|---|
| Associate Data Engineer | Manulife Bank Data | Azure · Databricks · Python · SQL | MBA @ McMaster ('27) |

> **1 row returned.** Data-quality checks passed. Coffee levels within expected range.

---

### ♟️ My career as a chess game

Plenty of people have played chess before me, so I wrote my career down the same way chess games get recorded.

```
[Event  "Aidan Mathew vs. The Industry"]
[Site   "Ontario, Canada"]
[Opening "McMaster Gambit: 16 months of co-op across four industries"]

 1. Geotab        Web Developer          2021   ! first REST APIs, first real codebase
 2. PointClickCare iOS (Swift / Realm)   2022   ! shipped 25+ clinical charting assessments
 3. CIBC          Application Developer  2023     commercial banking & payments tech
 4. Manulife      Software Engineer      2024   !! cut a 33-minute process down to 3
 5. B.Eng.Mgt     Computer Eng. & Mgmt   2025     McMaster, castled safely 🏰
 6. Manulife      Platform Reliability   2025     observability, New Relic, keeping the lights on
 7. Manulife      Data Engineer          2026   … position is developing
 8. MBA           McMaster               2027   ?! business on the board, tech underneath

*  game in progress
```

---

### 🏗️ What I'm building

**[`chess-lakehouse`](https://github.com/aidanmathew/chess-lakehouse)**: my two favourite things in one repo.
A medallion lakehouse for the [Lichess open database](https://database.lichess.org), the free archive of every rated game played on Lichess.

```
  zstd dumps ──▶ 🥉 bronze ──▶ 🥈 silver ──▶ 🥇 gold ──▶ SQL box on my website
                   raw          parsed +       openings ·
                   chunks       validated      speed trends ·
                                (quarantine)   rating upsets
```

- **2.9M games** from 15 months, processed in **~9 minutes on 4 cores**
- The same PySpark code writes **Parquet locally** and **Delta tables in Unity Catalog** on Databricks, and both give exactly the same results
- My data-quality checks caught Lichess **silently changing its game-link format**, a change that had merged **200,000 games into one** 🕵️
- You can query the gold tables yourself at **[aidanmathew.github.io](https://aidanmathew.github.io)**. Try asking which openings win at 1400 blitz.

---

### 🧰 Tools I reach for

<p>
  <img src="https://skillicons.dev/icons?i=azure,python,postgres,docker,git,github&theme=dark" />
</p>

`Databricks` · `Apache Spark` · `Azure Data Factory` · `ADLS` · `Synapse` · `Unity Catalog` · `Power BI` · `pandas` · `React` · `Node.js` · `Java` · `Swift` · `C/C++`

**Learning right now:** 📜 Databricks Data Engineer Associate · 📜 Azure Data Engineer (DP-203) · 🤖 agentic AI

---

### 🧩 Things the résumé doesn't say

- 🏀 Grew up playing **basketball and soccer**. I still think the best teams win on fundamentals.
- 🎵 I **play music**. Practising scales teaches you the same thing as writing unit tests: boring reps make the hard parts easy later.
- ♟️ I **read and play chess**, and lately I query it too.
- 🧑‍🏫 Spent several terms as a **TA for first-year engineering design** at McMaster. Explaining things to other people is still how I learn best.
- 🌐 This profile started with a website I built after my first co-op. [It's still around](https://aidanmathew.github.io) and has grown up a lot since.

---

<div align="center">

[![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=aidanmathew&langs_count=6&layout=compact&theme=transparent&hide_border=true)](https://github.com/anuraghazra/github-readme-stats)

<sub>Thanks for stopping by. If you've got a data problem, or want a game of chess, say hi.</sub>

</div>
