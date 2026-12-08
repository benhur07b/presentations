---
style: 2026/map-sheet
title: 'Assemble. Estimate.<br>Publish. <em>Detect</em>.'
subtitle: 'Python for Survey Statistics<br>9–11 December 2026<br>Philippine Statistics Authority'
project: 'Learn Python with BNHR'
tagline:
  less: by hand
  more: by code
place: psa-hq
page_title: 'Python for Survey Statistics, 9–11 December 2026'
favicon: '../assets/favicon.svg'
share:
  url: 'https://bnhr.xyz/presentations/2026-12-09-python-survey-statistics/'
  description: 'The room deck of Python for Survey Statistics (Philippine Statistics Authority, 9–11 December 2026): how the course works and its tools, each day''s plan, and the codes for every test and check-in.'
---

<link rel="stylesheet" href="deck.css">

## Hi, I'm *Ben*.

<p class="kicker">[open] technology and geospatial consultant</p>

<div class="about">
<img class="avatar" src="img/about/avatar.png" alt="Avatar: a paper clip with eyes">
<div class="terminal">
<div class="bar"><i></i><i></i><i></i></div>
<div class="screen">
<div class="prompt">ben@psa:~$ ./intro.sh</div>
<div>&gt; Hi, my name is Ben.</div>
<div>&gt; I'm an open technology and digital autonomy advocate.</div>
<div>&gt; I also make a living building cool stuff that help people and organizations make the most of open technologies through BNHR, SmartCT, and the Civic Literacy Initiative.</div>
</div>
</div>
<div class="qr-col"><img class="qr" src="img/about/qr.png" alt="QR code for facebook.com/bnhr.xyz"><p class="qr-caption">facebook.com/<wbr><span class="nw">bnhr.xyz</span></p></div>
</div>

Note:
(08:15, after PSA's opening programme if there is one.) Good morning. I'm Ben. I build tools that help people and organizations make the most of open technologies, through BNHR, SmartCT and the Civic Literacy Initiative, and I teach them. With me are your training assistants for the three days.

---

## I make maps and data tools, and *teach* them.

<div class="about">
<img class="portfolio" src="img/about/portfolio.png" alt="Maps of the Philippines made with open data and free software, and photos from workshops">
<div class="qr-col"><img class="qr" src="img/about/qr.png" alt="QR code for facebook.com/bnhr.xyz"><p class="qr-caption">facebook.com/<wbr><span class="nw">bnhr.xyz</span></p></div>
</div>

Note:
Some of the work: maps made from open data with free software, and some of the rooms I have taught in. Every tool in this course is open source too, and the course folder is yours to keep.

---

<!-- .slide: class="toc-slide" -->

## Contents

<ol class="toc-list">
<li>Introduction to the training</li>
<li>Day 1 · Assemble: from regional databases to a clean flat table</li>
<li>Day 2 · Estimate and publish: from a flat table to published estimates</li>
<li>Day 3 · Detect: finding anomalies, and the capstone</li>
</ol>

Note:
This one deck runs all three days. This morning: how the training works and the tools, then Day 1. Each morning after this I open the deck at that day's section; in between we work in the notebooks, and I come back here for the tests, the check-ins and the end of the day.

---

<!-- .slide: class="section-slide" -->
<span class="section-label">Introduction to the training</span>

# How the next three days *work*.

Note:
Five minutes on how the course works and the tools, then the day's pre-test, then your laptops.

---

## One survey goes through the same *four* stages.

<div class="steps" style="--n: 4">
<div class="step ours"><div class="n">Day 1</div><div class="name">Assemble</div><div class="what">Every region in one query, the keys matched, edit rules and duplicates: one clean flat table.</div></div>
<div class="step"><div class="n">Day 2</div><div class="name">Estimate</div><div class="what">Categories from codes, then totals, means and proportions under the design, with SE, CV and CI.</div></div>
<div class="step"><div class="n">Day 2</div><div class="name">Publish</div><div class="what">Every table at every level in one formatted workbook, from one script.</div></div>
<div class="step"><div class="n">Day 3</div><div class="name">Detect</div><div class="what">The records that need a second look, by rules, by statistics and by machine learning.</div></div>
</div>

<p class="steps-note">Each step is code you can run again on the next round, not a week of work by hand.</p>

Note:
Every survey's processing follows the same path, and the course follows it in order. Today, Assemble: from the regional databases to one flat table you trust. Tomorrow, Estimate and Publish: design-based estimates with their precision, and the workbook a director reads. Friday, Detect: which records need a second look, first by rules and statistics, then with machine learning. Then the capstone, where your group does all four on data you have not seen.

---

## The survey is *invented*, and kept the way survey data often is.

<div class="rows">
<div><b>The survey</b>&nbsp; the Survey of Fishing Households 2025: households, members, fishing units, boats, gear, catch</div>
<div><b>One database per region</b>&nbsp; Regions I, IV-A and VII, each a DuckDB file with the same ten tables</div>
<div><b>The capstone's batch</b>&nbsp; Regions II and XI, with problems no module showed you</div>
</div>

<p class="steps-note">The places are real (the PSGC); the households, numbers and defects are made up: break, share and show them freely.</p>

Note:
All the data is synthetic: the places come from the PSGC, everything else is invented for the course. It is kept the way survey data often is: one database per region, codes stored as numbers, keys typed by hand. Every defect in it is there on purpose, and the lessons find them. You are also welcome to bring your own data; it stays on your laptop.

---

## Every day has the same *shape*.

<div class="rows">
<div><b>Morning</b>&nbsp; a pre-test of the day's questions, before we start</div>
<div><b>Blocks</b>&nbsp; hands-on in the notebooks, a short check-in at the end of every module</div>
<div><b>Last module done</b>&nbsp; the pre-test's questions again, then the ones the room found hardest</div>
</div>

<p class="steps-note">None of the quizzes count toward anything. They tell us what to go over.</p>

Note:
The rhythm repeats, so after today you know what comes next. The pre-test and the post-test are the same questions, so after the day's last module you see what you learned. The check-ins are a few questions and a traffic light, three minutes, and they tell the training assistants which tables to visit first. Nothing counts toward a grade or the certificate.

---

## Four house rules for the *room*.

<div class="numbered">
<div><span class="n">1</span><span class="t"><b>Ask anytime</b>Interrupt me, out loud. Disagreeing is welcome.</span></div>
<div><span class="n">2</span><span class="t"><b>08:00 to 17:00</b>Breaks at 10:00 and 14:30, lunch at 12:00.</span></div>
<div><span class="n">3</span><span class="t"><b>Never edit <code>data/</code> by hand</b>The databases stay as they arrived; your code does the fixing.</span></div>
<div><span class="n">4</span><span class="t"><b>Your data stays with you</b>Files you bring stay on your laptop.</span></div>
</div>

Note:
Four rules. Ask anytime: if I lose you, say so, out loud; you will not be the only one. The day runs 08:00 to 17:00, with breaks at 10:00 and 14:30 and lunch at 12:00; times may shift a little with how the room is doing. The data folder holds the databases exactly as they arrived: never fix them by hand, because the point is that your code does the fixing, the same way every round. And if you bring your own data, it stays on your laptop; nothing is uploaded anywhere.

---

## Ask your table first, *then* raise a hand.

<div class="numbered">
<div><span class="n">1</span><span class="t"><b>Your table</b>Same data, same problems: ask them first.</span></div>
<div><span class="n">2</span><span class="t"><b>A raised hand</b>A training assistant comes to you.</span></div>
<div><span class="n">3</span><span class="t"><b>The checks</b>A red check says which input failed and what your code returned.</span></div>
<div><span class="n">4</span><span class="t"><b>Stuck for ten minutes?</b>Open the companion. Still stuck, we paste the solution in.</span></div>
</div>

Note:
Every exercise is yours to do on your own laptop, but you are not alone with it. Your tablemates work on the same files, so ask them first. If the table is stuck, raise a hand. Every exercise has a check: a red check tells you which input failed and what your function returned, never the answer. If an exercise has held you for ten minutes, open the companion, next slide. If you still cannot move, say so: a training assistant pastes the solution in, so the sections after it keep running.

---

## The companion explains every solution, and *why it works*.

<div class="split qr-split">
<div>
<div class="rows">
<div><b>Every check</b>&nbsp; links to its exercise in the companion</div>
<div><b>Every answer</b>&nbsp; stays closed until you click to open it</div>
<div><b>After the training</b>&nbsp; the workbook and its companion stay online, free</div>
</div>
</div>
<div class="qr-col"><img class="qr" src="img/qr/workbook-python-survey-statistics.svg" alt="QR code for the Python for Survey Statistics workbook"><p class="qr-caption"><span class="nw">learn-python.bnhr.xyz/</span><wbr><span class="nw">survey-statistics/</span><wbr><span class="nw">00-about/</span></p></div>
</div>

Note:
The course has a companion on the Learn Python site: for every exercise, the solution and why it works. You rarely need the address, because every check links to its exercise there. The code opens the course's workbook, with every module and every notebook to read, and the companion beside them. Every answer stays closed until you click to open it, so nobody reads one by accident. Try first: the ten minutes are where the learning happens. The site stays online after the course, for when your own survey's next round arrives.

---

## uv brings the right Python, and keeps it *in the course folder*.

<div class="rows">
<div><b>One download</b>&nbsp; the Python and packages the course was tested with, up to 400 MB</div>
<div><b>Inside the course folder</b>&nbsp; nothing you install here changes any Python you already have</div>
<div><b><code>uv run</code></b>&nbsp; runs a command with the course's Python, so you never choose one</div>
</div>

<p class="steps-note">You installed it with the setup guide. A training assistant has the installer on a USB stick if you didn't.</p>

Note:
The first of the two tools. uv is a small program that downloads the version of Python the course was tested with, 3.14, and every package the course needs, and keeps them inside the course folder. Whatever Python your office laptop already has stays untouched. You never pick a Python: uv run takes care of it. The room has internet, so anyone who did not finish the setup guide does it now, with a training assistant.

---

## marimo notebooks are cells that *update each other*.

<div class="rows">
<div><b>A cell</b>&nbsp; holds Python, or SQL; its result appears above the code</div>
<div><b>Change a cell</b>&nbsp; every cell that uses it runs again, so there is no order to remember</div>
<div><b>Each name lives in one cell</b>&nbsp; a second <code>total = …</code> elsewhere is an error, not a surprise</div>
<div><b>Saved as you go</b>&nbsp; each notebook is a plain Python file in the course folder</div>
</div>

<p class="steps-note">You start both with one command: <code>uv run marimo edit</code></p>

Note:
The second tool. A marimo notebook is a list of cells. When you change one, every cell that depends on it reruns by itself, so a notebook never shows a result from code you have since changed. That is also why each name may be created in only one cell. Every notebook is a plain Python file, which is how the tabulation on Day 2 becomes one script.

---

## The notebooks are numbered *in course order*.

| Numbers | What they are |
|:--|:--|
| `00` | The agenda, and `00_start.py`: your laptop ready, the survey, R to pandas and polars |
| `10`–`30` | Day 1: the flat table, matching keys, edit rules |
| `40`–`60` | Day 2: recode and tabulate, estimates under the design, publishing the tables |
| `70`, `80`, `99` | Day 3: anomalies by rule and statistics, with machine learning, and the capstone |
| `35`, `85` | Debugging drills: a flat table that lies, a detector that flags the wrong rows |
| `36`, `61`, `81`, `86` | Stretch exercises, for when you finish early |
| `95`–`97` | Reference, at any time: from R to Python, survey sampling in one page, the glossary |

Note:
When you open marimo you see the notebooks in this order. If you work in R, 95 sets each R step you know beside its Python, and 96 explains survey sampling on one page. The stretch notebooks are harder exercises with less help. Notebook 86 is a showcase of AI agents for the pipeline: read it after the course.

---

<!-- .slide: class="section-slide" -->
<span class="section-label">Wednesday 9 December</span>

# Day 1. From regional databases to a clean *flat table*.

---

## Today, you *assemble* the survey.

<div class="steps" style="--n: 4">
<div class="step"><div class="n">08:45 · module 1</div><div class="name">Start here</div><div class="what">Laptops ready; the survey's tables, keys and codebook; R to pandas and polars.</div></div>
<div class="step"><div class="n">10:15 · module 2</div><div class="name">Get the tables</div><div class="what">Every region in one query, codes kept whole, one flat table as Parquet.</div></div>
<div class="step"><div class="n">13:00 · module 3</div><div class="name">Match the keys</div><div class="what">The rows with no match, which part of a key differs, repairs with an audit flag.</div></div>
<div class="step ours"><div class="n">14:45 · module 4</div><div class="name">Edit rules</div><div class="what">Rules as data, an edit log, and duplicates for a referral list.</div></div>
</div>

<p class="steps-note">In <code>00_start.py</code>, <code>10_flat_table.py</code>, <code>20_key_matching.py</code> and <code>30_edit_rules.py</code>.</p>

Note:
Today's plan in four modules. First the laptops and the survey itself: its tables, its keys and its codebook, before we touch it. Then every region in one DuckDB query, with the codes kept whole and the rows counted. After lunch, the rows that don't match between a household and its fishing units, and why. Last, the edit rules, written once as data and run as code, and the duplicates.

---

## Day 1, *hour by hour*.

| Time | What |
|:--|:--|
| 08:30 | **Pre-test** |
| 08:45–10:00 | Module 1, Start here · **check-in** |
| 10:15–12:00 | Module 2, Get the tables · **check-in** |
| 13:00–14:30 | Module 3, Match the keys · **check-in** |
| 14:45–16:40 | Module 4, Edit rules and duplicates · **check-in** |
| 16:40–17:00 | **Post-test**; the hardest questions; exit ticket |

Note:
Breaks at 10:00 and 14:30, lunch at 12:00. Each module ends with its check-in, five minutes. Times may shift with the room.

---

## A test takes about *ten* minutes, and comes back after the day's last module.

<div class="steps" style="--n: 4">
<div class="step"><div class="n">1</div><div class="name">Your name and table</div><div class="what">A first name is enough. Write your table the same way every time, like Table 3.</div></div>
<div class="step"><div class="n">2</div><div class="name">Answer and submit</div><div class="what">Nothing says which answers are right, yet.</div></div>
<div class="step"><div class="n">3</div><div class="name">Hand in the file</div><div class="what">Submitting downloads a small file. Give it to a training assistant.</div></div>
<div class="step ours"><div class="n">4</div><div class="name">After the post-test</div><div class="what">A passphrase shows your score, the right answers and why.</div></div>
</div>

Note:
How a test works, once, for all three days. Open the link on your phone or laptop, give your first name and your table. Your table matters: the pre-test and the post-test are matched by name and table, so write it exactly the same way both times, like "Table 3". Answer and submit; the page downloads a small file with your answers, which a training assistant collects. After the post-test, when everyone's file is in, I announce a passphrase: type it on the page and it shows your score, your morning score beside it, and every question with the right answer and the explanation.

---

## Day 1 pre-test: nobody expects you to know these *yet*.

<bnhr-timer minutes="10" extra="3"></bnhr-timer>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day1-1-pre-test.svg" alt="QR code for the Day 1 pre-test"><p class="qr-caption"><b>The test</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">day1-test/</span><wbr><span class="nw">pre/</span></p></div>
</div>

Note:
Day 1: Start here, Get the tables: from regional databases to one flat table, Match the keys, Edit rules and duplicates (pre-test). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Is your laptop ready? Start marimo *in the course folder*.

```bash
uv run marimo edit
```

<p class="after-command">Your browser opens on the list of notebooks. Start with <code>00_start.py</code> and run its first cell: every line of its readiness check should say <b>yes</b>.</p>

<div class="callout">A line that says <b>no</b> says what to do in its last column.</div>

Note:
(08:45.) In a terminal, in your survey-statistics folder, type uv run marimo edit. The first time, uv downloads Python and the packages, so give it a few minutes. In 00_start, run the readiness check first. Then the survey's tables, keys and codebook, and the tidyverse steps you know, in pandas and polars. If the browser does not open, copy the address that starts with localhost:2718 from the terminal, all of it, into the browser.

---

## Check-in: Start here.

<bnhr-timer minutes="3" extra="1"></bnhr-timer>

<div class="lights"><span><span class="dot light-green"></span>On my own data tomorrow</span><span><span class="dot light-yellow"></span>With the notes</span><span><span class="dot light-red"></span>Not yet</span></div>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day1-2-check-in.svg" alt="QR code for Check-in: Start here"><p class="qr-caption"><b>The check-in</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">start-here/</span></p></div>
</div>

Note:
Check-in: Start here (check-in). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Reading a MySQL server is *optional*.

<div class="rows">
<div><b>No server?</b>&nbsp; Read on: the cell shows what it would run, and nothing after it needs one</div>
<div><b>One at work?</b>&nbsp; Point the form at it: the same <code>ATTACH</code> reads any MySQL server you can reach</div>
<div><b>The room's</b>&nbsp; Ask a training assistant for its address; user <code>learner</code>, password <code>learner</code></div>
</div>

<p class="steps-note">Module 2, its last section. The DuckDB files stand in for the server everywhere else.</p>

Note:
(About 11:30, module 2's last section.) This part is optional. Every exercise reads the DuckDB files; the last section shows the same queries against a MySQL server, through DuckDB's mysql extension. If your office runs MySQL and you can reach it from this laptop, use your own. Never type a real password into a notebook you share: the form asks for it. The room server is on the training machine only if we started it: docker compose up -d in the kit's survey-statistics/mysql folder.

---

## Check-in: Get the tables.

<bnhr-timer minutes="3" extra="1"></bnhr-timer>

<div class="lights"><span><span class="dot light-green"></span>On my own data tomorrow</span><span><span class="dot light-yellow"></span>With the notes</span><span><span class="dot light-red"></span>Not yet</span></div>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day1-3-check-in.svg" alt="QR code for Check-in: Get the tables: from regional databases to one flat table"><p class="qr-caption"><b>The check-in</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">get-the-tables-from-regional-databases-to-one-flat-table/</span></p></div>
</div>

Note:
Check-in: Get the tables: from regional databases to one flat table (check-in). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Check-in: Match the keys.

<bnhr-timer minutes="3" extra="1"></bnhr-timer>

<div class="lights"><span><span class="dot light-green"></span>On my own data tomorrow</span><span><span class="dot light-yellow"></span>With the notes</span><span><span class="dot light-red"></span>Not yet</span></div>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day1-4-check-in.svg" alt="QR code for Check-in: Match the keys"><p class="qr-caption"><b>The check-in</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">match-the-keys/</span></p></div>
</div>

Note:
Check-in: Match the keys (check-in). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Check-in: Edit rules and duplicates.

<bnhr-timer minutes="3" extra="1"></bnhr-timer>

<div class="lights"><span><span class="dot light-green"></span>On my own data tomorrow</span><span><span class="dot light-yellow"></span>With the notes</span><span><span class="dot light-red"></span>Not yet</span></div>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day1-5-check-in.svg" alt="QR code for Check-in: Edit rules and duplicates"><p class="qr-caption"><b>The check-in</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">edit-rules-and-duplicates/</span></p></div>
</div>

Note:
Check-in: Edit rules and duplicates (check-in). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Day 1 post-test: the same questions, *again*.

<bnhr-timer minutes="8" extra="3"></bnhr-timer>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day1-6-post-test.svg" alt="QR code for the Day 1 post-test"><p class="qr-caption"><b>The test</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">day1-test/</span><wbr><span class="nw">post/</span></p></div>
</div>

Note:
Day 1: Start here, Get the tables: from regional databases to one flat table, Match the keys, Edit rules and duplicates (post-test). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

<!-- .slide: class="subsection-slide" -->
<span class="section-label">Day 1 · the post-test</span>

# The questions the room found *hardest*.

Note:
(16:50.) Announce the passphrase now. Then open the summary page with today's files and project the room view: the share right before and after, then the questions fewest got right, one at a time, with how many chose each option and why the right one is right.

---

## Exit ticket: one sentence before you go.

<div class="callout">
<p class="big-line">Which problem in your own survey's files would have slipped through today?</p>
</div>

<p class="steps-note">Leave it with a training assistant on your way out. Tomorrow morning, a flat table that lies.</p>

Note:
One sentence, your own files, not the course's. We read them tonight by table, and they decide what we go over again tomorrow morning. See you at 08:00.

---

<!-- .slide: class="section-slide" -->
<span class="section-label">Thursday 10 December</span>

# Day 2. From a flat table to *published* estimates.

Note:
(08:00.) Good morning. First the Day 2 update, then the debugging drill, then the pre-test.

---

## The Day 2 notebooks arrive as an *update*.

```bash
uv run python -m zipfile -e survey-statistics-day2-update.zip ..
```

<p class="after-command">Copy the zip <b>into</b> your <code>survey-statistics</code> folder, run this there, then refresh the list of notebooks. Your own notebooks are never touched.</p>

<div class="alert">Don't unzip it by double-clicking: on a Mac that makes a second folder instead of adding to yours.</div>

Note:
If you got the full course zip before the course, you already have every day: skip this. Everyone else: copy the update zip into your survey-statistics folder, and in a terminal in that folder run this line. The two dots at the end matter: they unzip into the folder above, so the files land next to yours. The update has only today's new files and the shared files you never edit, so yesterday's work is safe.

---

## Six bugs in a flat table that *looks right*.

<div class="numbered">
<div><span class="n">1</span><span class="t"><b>Predict</b>What should this step give? Say it before you run it.</span></div>
<div><span class="n">2</span><span class="t"><b>Trace</b>Run it, and find where it stops being true.</span></div>
<div><span class="n">3</span><span class="t"><b>Fix</b>The smallest change that turns the check green.</span></div>
<div><span class="n">4</span><span class="t"><b>Explain</b>One sentence your table could repeat.</span></div>
</div>


Note:
(08:15.) The drill is retrieval practice on Day 1: six bugs in building the flat table, each one a mistake people really make. Every check starts red for the reason the text gives. Work in pairs at your table. At 08:55 we take two bugs together: which table found it fastest, and how.

---

## Today, you *estimate* and *publish*.

<div class="steps" style="--n: 3">
<div class="step"><div class="n">09:15 · module 5</div><div class="name">Recode and tabulate</div><div class="what">Categories from codes; distinct counts at national, regional and provincial levels.</div></div>
<div class="step"><div class="n">11:00 · module 6</div><div class="name">Estimate under the design</div><div class="what">Weights, strata, PSUs and the fpc in svy; totals, means and proportions with SE, CV and CI.</div></div>
<div class="step ours"><div class="n">14:55 · module 7</div><div class="name">Publish the tables</div><div class="what">Every table at every level in one formatted workbook, from one script.</div></div>
</div>

<p class="steps-note">In <code>40_recode_and_tabulate.py</code>, <code>50_design_estimates.py</code> and <code>60_publish_tables.py</code>.</p>

Note:
Three modules. Recoding first: the categories a table reports, made from the codes. Then the longest module of the course: the design in words and in svy, and estimates with their standard errors, CVs and confidence intervals by domain, set beside the sample's own counts. If you use ReGenesees in R, the module translates it call by call. Last, the tables into a workbook a director can read, written by one script that gives the same result on every run.

---

## Day 2, *hour by hour*.

| Time | What |
|:--|:--|
| 08:15–09:00 | Debugging drill: a flat table that lies |
| 09:00 | **Pre-test** |
| 09:15–11:00 | Module 5, Recode and tabulate · **check-in** |
| 11:00–14:55 | Module 6, Estimate under the survey design · **check-in** |
| 14:55–15:55 | Module 7, Publish the tables · **check-in** |
| 15:55–17:00 | **Post-test**; flex time; the hardest questions; exit ticket |

Note:
Breaks at 10:00 and 14:30, lunch at 12:00. Module 6 runs over lunch. The flex time, 16:05 to 16:45, is for catching up, or for the stretch exercises on processing and tabulation (36 and 61).

---

## Day 2 pre-test: nobody expects you to know these *yet*.

<bnhr-timer minutes="10" extra="3"></bnhr-timer>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day2-1-pre-test.svg" alt="QR code for the Day 2 pre-test"><p class="qr-caption"><b>The test</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">day2-test/</span><wbr><span class="nw">pre/</span></p></div>
</div>

Note:
Day 2: Recode and tabulate, Estimate under the survey design, Publish the tables (pre-test). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Check-in: Recode and tabulate.

<bnhr-timer minutes="3" extra="1"></bnhr-timer>

<div class="lights"><span><span class="dot light-green"></span>On my own data tomorrow</span><span><span class="dot light-yellow"></span>With the notes</span><span><span class="dot light-red"></span>Not yet</span></div>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day2-2-check-in.svg" alt="QR code for Check-in: Recode and tabulate"><p class="qr-caption"><b>The check-in</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">recode-and-tabulate/</span></p></div>
</div>

Note:
Check-in: Recode and tabulate (check-in). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## The old way, ReGenesees in R; the new way, *svy*.

<div class="rows">
<div><b>The design</b>&nbsp; weights, strata, PSUs, population counts as the fpc, lonely PSUs: said once</div>
<div><b>Every estimate</b>&nbsp; a total, a mean or a proportion by domain, with its SE, CV and CI</div>
<div><b>Beside the sample</b>&nbsp; weighted estimates next to the sample's own counts, at three levels</div>
</div>

<p class="steps-note">Module 6 translates a ReGenesees call to svy, call by call.</p>

Note:
(13:15, module 6's second half.) If your office estimates with ReGenesees, this is where the two meet. The design is described once, in words and then in svy, and every estimate after it carries its precision. A figure without its CV is a figure nobody should publish.

---

## Check-in: Estimate under the survey design.

<bnhr-timer minutes="3" extra="1"></bnhr-timer>

<div class="lights"><span><span class="dot light-green"></span>On my own data tomorrow</span><span><span class="dot light-yellow"></span>With the notes</span><span><span class="dot light-red"></span>Not yet</span></div>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day2-3-check-in.svg" alt="QR code for Check-in: Estimate under the survey design"><p class="qr-caption"><b>The check-in</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">estimate-under-the-survey-design/</span></p></div>
</div>

Note:
Check-in: Estimate under the survey design (check-in). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Check-in: Publish the tables.

<bnhr-timer minutes="3" extra="1"></bnhr-timer>

<div class="lights"><span><span class="dot light-green"></span>On my own data tomorrow</span><span><span class="dot light-yellow"></span>With the notes</span><span><span class="dot light-red"></span>Not yet</span></div>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day2-4-check-in.svg" alt="QR code for Check-in: Publish the tables"><p class="qr-caption"><b>The check-in</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">publish-the-tables/</span></p></div>
</div>

Note:
Check-in: Publish the tables (check-in). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Day 2 post-test: the same questions, *again*.

<bnhr-timer minutes="8" extra="3"></bnhr-timer>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day2-5-post-test.svg" alt="QR code for the Day 2 post-test"><p class="qr-caption"><b>The test</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">day2-test/</span><wbr><span class="nw">post/</span></p></div>
</div>

Note:
Day 2: Recode and tabulate, Estimate under the survey design, Publish the tables (post-test). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

<!-- .slide: class="subsection-slide" -->
<span class="section-label">Day 2 · the post-test</span>

# The questions the room found *hardest*.

Note:
(16:05, or after the flex time at 16:45 if the room prefers.) Passphrase, then the room view, one question at a time.

---

## Exit ticket: one sentence before you go.

<div class="callout">
<p class="big-line">Which of your office's tables would you publish with its CV first?</p>
</div>

<p class="steps-note">Leave it with a training assistant on your way out. Tomorrow: what is wrong in the survey, and the capstone.</p>

Note:
One sentence. We read them tonight. See you at 08:00.

---

<!-- .slide: class="section-slide" -->
<span class="section-label">Friday 11 December</span>

# Day 3. Finding anomalies, and the *capstone*.

Note:
(08:00.) Good morning. The Day 3 update, then a review of yesterday, then the pre-test.

---

## The Day 3 notebooks arrive as an *update*.

```bash
uv run python -m zipfile -e survey-statistics-day3-update.zip ..
```

<p class="after-command">The same way as yesterday's: copy it <b>into</b> your <code>survey-statistics</code> folder, run this there, refresh the list.</p>

Note:
Skip it if you have the full course zip. The capstone's batch is already in your data folder, in data/batch2.

---

<!-- .slide: class="subsection-slide" -->
<span class="section-label">Day 2, again</span>

# Yesterday's hardest *question*.

Note:
(08:15, twenty minutes.) Open the summary page with yesterday's post-test files and go to the question fewest got right. Ask a table to explain the right answer before you show it. Then one more, from the exit tickets.

---

## Today, you *detect* what needs a second look.

<div class="steps" style="--n: 3">
<div class="step"><div class="n">08:50 · module 8</div><div class="name">By rule and by statistics</div><div class="what">Invalid, implausible, unusual; IQR, robust z, Hidiroglou-Berthelot; interviewer indicators.</div></div>
<div class="step"><div class="n">11:10 · module 9</div><div class="name">With machine learning</div><div class="what">Isolation Forest, LOF and ECOD, judged against the rules; a classifier on past edits.</div></div>
<div class="step ours"><div class="n">14:00 · capstone</div><div class="name">The whole pipeline</div><div class="what">A new batch, in groups, from its databases to a review table.</div></div>
</div>

<p class="steps-note">In <code>70_anomalies_rules.py</code>, <code>80_anomalies_ml.py</code> and <code>99_capstone.py</code>.</p>

Note:
Two modules, then the capstone. First, what is wrong and what is only unusual, found by rules and by statistics, within groups, and ranked into one review table. Then machine learning: three detectors on features from survey rows, judged against the defects we know and the rules you wrote, including when it adds nothing. Then a classifier trained on last round's edits. After the post-test, the capstone.

---

## Day 3, *hour by hour*.

| Time | What |
|:--|:--|
| 08:35 | **Pre-test** |
| 08:50–11:10 | Module 8, Anomalies by rule and by statistics · **check-in** |
| 11:10–13:50 | Module 9, Anomalies with machine learning · **check-in** |
| 13:50 | **Post-test** |
| 14:00–15:45 | Capstone, in groups |
| 15:45–17:00 | Presentations; closing |

Note:
Breaks at 10:00 and 14:30, lunch at 12:00. Module 9 runs over lunch. The post-test comes before the capstone, so the capstone has the whole afternoon.

---

## Day 3 pre-test: nobody expects you to know these *yet*.

<bnhr-timer minutes="10" extra="3"></bnhr-timer>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day3-1-pre-test.svg" alt="QR code for the Day 3 pre-test"><p class="qr-caption"><b>The test</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">day3-test/</span><wbr><span class="nw">pre/</span></p></div>
</div>

Note:
Day 3: Anomalies by rule and by statistics, Anomalies with machine learning (pre-test). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Check-in: Anomalies by rule and by statistics.

<bnhr-timer minutes="3" extra="1"></bnhr-timer>

<div class="lights"><span><span class="dot light-green"></span>On my own data tomorrow</span><span><span class="dot light-yellow"></span>With the notes</span><span><span class="dot light-red"></span>Not yet</span></div>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day3-2-check-in.svg" alt="QR code for Check-in: Anomalies by rule and by statistics"><p class="qr-caption"><b>The check-in</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">anomalies-by-rule-and-by-statistics/</span></p></div>
</div>

Note:
Check-in: Anomalies by rule and by statistics (check-in). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Check-in: Anomalies with machine learning.

<bnhr-timer minutes="3" extra="1"></bnhr-timer>

<div class="lights"><span><span class="dot light-green"></span>On my own data tomorrow</span><span><span class="dot light-yellow"></span>With the notes</span><span><span class="dot light-red"></span>Not yet</span></div>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day3-3-check-in.svg" alt="QR code for Check-in: Anomalies with machine learning"><p class="qr-caption"><b>The check-in</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">anomalies-with-machine-learning/</span></p></div>
</div>

Note:
Check-in: Anomalies with machine learning (check-in). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Day 3 post-test: the same questions, *again*.

<bnhr-timer minutes="8" extra="3"></bnhr-timer>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day3-4-post-test.svg" alt="QR code for the Day 3 post-test"><p class="qr-caption"><b>The test</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">day3-test/</span><wbr><span class="nw">post/</span></p></div>
</div>

Note:
Day 3: Anomalies by rule and by statistics, Anomalies with machine learning (post-test). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

<!-- .slide: class="subsection-slide" -->
<span class="section-label">Day 3 · the post-test</span>

# The questions the room found *hardest*.

Note:
(14:00, five minutes taken from the capstone.) Passphrase, then the room view: the two hardest questions only, so the capstone starts by 14:05.

---

## A new batch arrives, and *your group* builds it.

<div class="rows">
<div><b>The data</b>&nbsp; Regions II and XI, in <code>data/batch2/</code>: the same ten tables, other households</div>
<div><b>The users</b>&nbsp; a director who won't sign a figure without its SE and CV; supervisors who can revisit 100 households</div>
<div><b>Baseline</b>&nbsp; the flat table, the matching report, the rules report, the domain table</div>
<div><b>Full</b>&nbsp; the director's workbook and the ranked review table, all six from one script</div>
</div>

<p class="steps-note">At least two kinds of defect no module showed you. Look at the data before you trust it.</p>

Note:
(14:05.) Your table is your group. Open 99_capstone.py and type your group's name. Spend the first half hour on the plan: who does which output, and in what order. Every function starts empty, and its check reads only what it returns, so any code that gives the right outputs passes. Groups that bring their own tables may run the same pipeline on them, in the room only. Take your break within the capstone, when it suits your group.

---

## Each group shows its pipeline, *output by output*.

<div class="rows">
<div><b>15:45</b>&nbsp; one laptop per group, on the projector in turn</div>
<div><b>Each group</b>&nbsp; your plan, what your pipeline found, what you would do next</div>
<div><b>Time</b>&nbsp; a hard stop per group, and a minute to switch</div>
</div>

<p class="steps-note">Then the closing: the evaluation and the certificates.</p>

Note:
(15:45, forty-five minutes.) Up to 8 minutes per group for 5 groups, 6 for 6. Keep the stop hard. Ask each group which defect it found that no module showed.

---

<!-- .slide: class="section-slide" -->
<span class="section-label">Python for Survey Statistics</span>

# Humayo kayo<br>at magpaka-<br>*open-source*.
