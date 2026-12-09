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
<li>Day 3 · Detect: finding anomalies, and the group finale</li>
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
Announce the passphrase now. Then open the summary page with today's files and project the room view: the share right before and after, then the questions fewest got right, one at a time, with how many chose each option and why the right one is right.

---

## Exit ticket: one sentence before you go.

<div class="callout">
<p class="big-line">Which problem in your own survey's files would have slipped through today?</p>
</div>

<p class="steps-note">Leave it with a training assistant on your way out. Tomorrow morning, a flat table that lies.</p>

Note:
One sentence, your own files, not the course's. We read them tonight by table, and they decide what we go over again tomorrow morning. See you tomorrow.

---

<!-- .slide: class="section-slide" -->
<span class="section-label">Thursday 10 December</span>

# Day 2. From a flat table to *published* estimates.

Note:
Good morning. First the Day 2 update, then how today works, then the tours.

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

## We changed the recipe, *because of day 1*.

<div class="rows">
<div><b>The course is your map</b><span>we walk through each module on screen, and you guess what the code does</span></div>
<div><b>The lab is where you learn</b><span>short problems, small steps, your own code</span></div>
<div><b>Your work on the big screen</b><span>we run your solutions and show a few</span></div>
<div><b>A group finale</b><span>on day 3, on data nobody has seen</span></div>
</div>

Note:
Day 1 showed us the modules were long and dense for this room. The course stays: the check-ins and tests come from it, and it is the full pipeline you take home. But you learn by doing, so most of the time now goes to the Survey Stats Lab's problems. Copying the companion's answers into the course is fine, from top to bottom, in a break or after the training.

---

## A problem is a question, in *small steps*.

<div class="rows">
<div><b>Each question</b><span>says what to show, and how to get there</span></div>
<div><b>Still stuck?</b><span>a worked example on a different question, folded under it</span></div>
<div><b>The primer</b><span>the code patterns P01 to P33, each with what it means</span></div>
<div><b>Your Explanation</b><span>the answer, why, the trap, and where it helps at work</span></div>
</div>

Note:
Open the lab with uv run marimo edit in the survey-stats-lab folder, then the problem in problems/. Every step is a plain cell: run it and see its result. Unlike the course, nothing hides in a setup cell or inside a function.

---

## Upload to *your own* folder.

<div class="split qr-split">
<div class="rows">
<div><b>Name it once</b><span>in <code>mp-exercises</code>, a folder <code>surname_firstname</code></span></div>
<div><b>Type your name</b><span>in the notebook's name cell: the box turns green</span></div>
<div><b>Upload the .py</b><span>from the lab's <code>problems</code> folder</span></div>
<div><b>Quizzes</b><span>go in <code>test-quizzes</code> › the quiz's own day</span></div>
</div>
<div class="qr-col"><img class="qr" src="img/qr/outputs-folder.svg" alt="QR code for the OUTPUTS folder"><p class="qr-caption"><b>The OUTPUTS folder</b></p></div>
</div>

Note:
The upload guide has the details, with pictures. Touch only your own files: everyone in the training can see the folder.

---

## Five groups of *four to six*.

<div class="rows">
<div><b>Sit together</b><span>and stay together on day 2 and day 3</span></div>
<div><b>Alone, then together</b><span>the core problems are yours; the picks and the finale are your group's</span></div>
<div><b>A name</b><span>small letters and hyphens, such as <code>group-3</code></span></div>
</div>

Note:
Groups form now, so the picks and the finale start on time.

---

## Day 2, *in order*.

<div class="two-column">
<div class="column">
<div class="column-header">Morning</div>
<ol class="in-order">
<li>Tours: modules 2, 3, 4 · check-ins</li>
<li><b>Post-test</b>, day 1</li>
<li><b>Pre-test</b>, day 2</li>
<li>Tour: module 5 · check-in</li>
<li>Problem 1</li>
<li>Problem 3</li>
</ol>
</div>
<div class="column">
<div class="column-header">Afternoon</div>
<ol class="in-order">
<li>Tour: module 6 · check-in</li>
<li>Problem 5</li>
<li>Tour: module 7 · check-in</li>
<li>The pick: Problems 2, 4, 6, 7</li>
<li>Exit ticket</li>
</ol>
</div>
</div>

Note:
The order, adapted after day 1. Breaks and lunch as usual.

---

## Module 2. A blank compared with 1 is *unknown*.

<div class="guess"><p class="guess-where">Exercise 2.3 · Fishing units still in the survey</p><p class="guess-q"><b>Guess.</b> The Try it shows 2,507 units. We change the unit's filter from <code>IS DISTINCT FROM 1</code> to <code>&lt;&gt; 1</code>. How many units are left?</p><p class="guess-opts"><b>A</b> 2,507 · <b>B</b> a few fewer · <b>C</b> 0</p></div>

Note:
The tour of module 2: why it matters, its setup cell, each section's example, then the live exercise. The room votes A, B, or C by a show of hands; then make the one change in the cell and let it run. The answers are on the facilitator guide.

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

## Module 3. A household id is unique only in its *region*.

<div class="guess"><p class="guess-where">Exercise 3.2 · Operators against the roster</p><p class="guess-q"><b>Guess 1.</b> We drop <code>region_code</code> from the join of operators to roster lines. What happens?</p><p class="guess-opts"><b>A</b> the same 9 rows · <b>B</b> more rows · <b>C</b> an error</p></div>

<div class="guess"><p class="guess-where">Exercise 3.3 · Catch keys with no unit</p><p class="guess-q"><b>Guess 2.</b> The survey has 27 orphan catch keys. We drop <code>region_code</code> from the key. How many now?</p><p class="guess-opts"><b>A</b> more than 27 · <b>B</b> 27 · <b>C</b> fewer than 27</p></div>

Note:
The tour of module 3: why it matters, its setup cell, each section's example, then the live exercise. The room votes A, B, or C by a show of hands; then make the one change in the cell and let it run. The answers are on the facilitator guide.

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

## Module 4. A blank is not a *pass*.

<div class="guess"><p class="guess-where">Exercise 4.5 · The runner</p><p class="guess-q"><b>Guess 1.</b> Some rules meet a blank. We let a blank count as a pass. The report has 83 rows. How many now?</p><p class="guess-opts"><b>A</b> 83 · <b>B</b> fewer · <b>C</b> more</p></div>

<div class="guess"><p class="guess-where">Exercise 4.7 · Every copy of a repeated key</p><p class="guess-q"><b>Guess 2.</b> We drop <code>region_code</code> from the unit key. How many rows does the list of units entered twice show?</p><p class="guess-opts"><b>A</b> the same 6 · <b>B</b> a dozen or so · <b>C</b> over a thousand</p></div>

Note:
The tour of module 4: why it matters, its setup cell, each section's example, then the live exercise. The room votes A, B, or C by a show of hands; then make the one change in the cell and let it run. The answers are on the facilitator guide.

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
Announce the passphrase now. Then open the summary page with today's files and project the room view: the share right before and after, then the questions fewest got right, one at a time, with how many chose each option and why the right one is right.

---

## Day 2 pre-test: nobody expects you to know these *yet*.

<bnhr-timer minutes="10" extra="3"></bnhr-timer>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day2-1-pre-test.svg" alt="QR code for the Day 2 pre-test"><p class="qr-caption"><b>The test</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">day2-test/</span><wbr><span class="nw">pre/</span></p></div>
</div>

Note:
Day 2: Recode and tabulate, Estimate under the survey design, Publish the tables (pre-test). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Today, you *estimate* and *publish*.

<div class="steps" style="--n: 3">
<div class="step"><div class="n">module 5</div><div class="name">Recode and tabulate</div><div class="what">Categories from codes; distinct counts at national, regional and provincial levels.</div></div>
<div class="step"><div class="n">module 6</div><div class="name">Estimate under the design</div><div class="what">Weights, strata, PSUs and the fpc in svy; totals, means and proportions with SE, CV and CI.</div></div>
<div class="step ours"><div class="n">module 7</div><div class="name">Publish the tables</div><div class="what">Every table at every level in one formatted workbook, from one script.</div></div>
</div>

<p class="steps-note">In <code>40_recode_and_tabulate.py</code>, <code>50_design_estimates.py</code> and <code>60_publish_tables.py</code>.</p>

Note:
Three modules. Recoding first: the categories a table reports, made from the codes. Then the longest module of the course: the design in words and in svy, and estimates with their standard errors, CVs and confidence intervals by domain, set beside the sample's own counts. If you use ReGenesees in R, the module translates it call by call. Last, the tables into a workbook a director can read, written by one script that gives the same result on every run.

---

## Module 5. Text sorts by *letter*, not by meaning.

<div class="guess"><p class="guess-where">Exercise 5.3 · Age groups as an ordered category</p><p class="guess-q"><b>Guess 1.</b> We delete <code>right=False</code>. How many operators are 10–17?</p><p class="guess-opts"><b>A</b> still 1 · <b>B</b> more than 1 · <b>C</b> none</p></div>

<div class="guess"><p class="guess-where">Exercise 5.7 · An unweighted table with every category</p><p class="guess-q"><b>Guess 2.</b> We turn the age groups into plain text before the crosstab. Where does "Under 10" land?</p><p class="guess-opts"><b>A</b> first row, as now · <b>B</b> last row, above Total · <b>C</b> it disappears</p></div>

Note:
The tour of module 5: why it matters, its setup cell, each section's example, then the live exercise. The room votes A, B, or C by a show of hands; then make the one change in the cell and let it run. The answers are on the facilitator guide.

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

## Problem 1. Fix the *pipeline*.

<p class="problem-q">A colleague's three-step script runs without an error, and its numbers are wrong. Find and fix each step.</p>

<p class="problem-file"><code>problems/mp01-fix-the-pipeline.py</code></p>

<ol class="do-steps">
<li>Type your name at the top: the box turns green.</li>
<li>Work through the questions; open <b>Still stuck?</b> when you need it.</li>
<li>Write your Explanation, in your own words.</li>
<li>Save, and upload to <code>mp-exercises</code> › your folder.</li>
</ol>

Note:
Read the question aloud, then let them work. Walk the room: send people to the Still stuck? box first, then to the primer pattern the question names. When the uploads are in, run them and show two or three on screen.

---

## Problem 3. Internet and *schooling*.

<p class="problem-q">How many households have internet, and does it depend on the head's education?</p>

<p class="problem-file"><code>problems/mp03-internet-and-education.py</code></p>

<ol class="do-steps">
<li>Type your name at the top: the box turns green.</li>
<li>Work through the questions; open <b>Still stuck?</b> when you need it.</li>
<li>Write your Explanation, in your own words.</li>
<li>Save, and upload to <code>mp-exercises</code> › your folder.</li>
</ol>

Note:
Read the question aloud, then let them work. Walk the room: send people to the Still stuck? box first, then to the primer pattern the question names. When the uploads are in, run them and show two or three on screen.

---

## Module 6. Filter first, and the *error* shrinks.

<div class="guess"><p class="guess-where">Section 2 · the cell “svy: the total of fishing units”</p><p class="guess-q"><b>Guess 1.</b> 5.5% of the households we interviewed run a large-scale unit. What share of all fishing households does the design say?</p><p class="guess-opts"><b>A</b> more than 5.5% · <b>B</b> about 5.5% · <b>C</b> less than 5.5%</p></div>

<div class="guess"><p class="guess-where">Section 2 · Domains: <code>by=</code> and <code>where=</code>, the switch</p><p class="guess-q"><b>Guess 2.</b> We keep only the 119 households that run a large-scale unit, then estimate their total of units. It stays 850, with an SE of 90.0. What does the SE become?</p><p class="guess-opts"><b>A</b> the same · <b>B</b> smaller · <b>C</b> larger</p></div>

Note:
The tour of module 6: why it matters, its setup cell, each section's example, then the live exercise. The room votes A, B, or C by a show of hands; then make the one change in the cell and let it run. The answers are on the facilitator guide.

---

## The old way, ReGenesees in R; the new way, *svy*.

<div class="rows">
<div><b>The design</b>&nbsp; weights, strata, PSUs, population counts as the fpc, lonely PSUs: said once</div>
<div><b>Every estimate</b>&nbsp; a total, a mean or a proportion by domain, with its SE, CV and CI</div>
<div><b>Beside the sample</b>&nbsp; weighted estimates next to the sample's own counts, at three levels</div>
</div>

<p class="steps-note">Module 6 translates a ReGenesees call to svy, call by call.</p>

Note:
If your office estimates with ReGenesees, this is where the two meet. The design is described once, in words and then in svy, and every estimate after it carries its precision. A figure without its CV is a figure nobody should publish.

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

## Problem 5. Figures you can *publish*.

<p class="problem-q">Mean income and the poverty rate by region: which can we publish?</p>

<p class="problem-file"><code>problems/mp05-estimates-under-the-design.py</code></p>

<ol class="do-steps">
<li>Type your name at the top: the box turns green.</li>
<li>Work through the questions; open <b>Still stuck?</b> when you need it.</li>
<li>Write your Explanation, in your own words.</li>
<li>Save, and upload to <code>mp-exercises</code> › your folder.</li>
</ol>

Note:
Read the question aloud, then let them work. Walk the room: send people to the Still stuck? box first, then to the primer pattern the question names. When the uploads are in, run them and show two or three on screen.

---

## Module 7. Every number goes out with its *CV*.

<div class="guess"><p class="guess-where">Section 1 · The estimates, by level</p><p class="guess-q"><b>Guess 1.</b> Nationally, large-scale operators have a CV of 10.9%. What are the six provinces' CVs?</p><p class="guess-opts"><b>A</b> about 11% · <b>B</b> 11% to 20% · <b>C</b> all over 20%</p></div>

<div class="guess"><p class="guess-where">Exercise 7.1 · Every level in one long table</p><p class="guess-q"><b>Guess 2.</b> We drop <code>.drop_duplicates()</code> from the provinces' names. What does the Try it cell give?</p><p class="guess-opts"><b>A</b> the same 10 rows · <b>B</b> 244 rows · <b>C</b> an error</p></div>

Note:
The tour of module 7: why it matters, its setup cell, each section's example, then the live exercise. The room votes A, B, or C by a show of hands; then make the one change in the cell and let it run. The answers are on the facilitator guide.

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

## The pick: each of you takes a *different* problem.

<p class="pick-list">Problems 2, 4, 6, 7</p>

| In your group | Who takes what |
|:--|:--|
| 4 people | one problem each |
| 5 people | two on Problem 6 |
| 6 people | two on Problem 6, two on Problem 7 |

Note:
Every group covers every problem. Two people on one problem sit side by side. Facilitators follow a problem, not a group: "Problem 2, hands up."

---

## Work, explain, then we go through it *together*.

<ol class="do-steps">
<li>Work on your problem, alone or with your pair.</li>
<li>Upload it to your own folder.</li>
<li><b>Teach-back:</b> explain it to your group, from your Explanation.</li>
<li>We go through each problem, and fix what we heard.</li>
</ol>

Note:
While groups explain, facilitators listen and note what is misunderstood; that is what our turn fixes.

---

## Exit ticket: one sentence before you go.

<div class="callout">
<p class="big-line">Which of your office's tables would you publish with its CV first?</p>
</div>

<p class="steps-note">Leave it with a training assistant on your way out. Tomorrow: what is wrong in the survey, and the group finale.</p>

Note:
One sentence. We read them tonight. See you tomorrow.

---

<!-- .slide: class="section-slide" -->
<span class="section-label">Friday 11 December</span>

# Day 3. Finding anomalies, and the *finale*.

Note:
Good morning. The Day 3 update, then yesterday's post-test, then today's pre-test.

---

## The Day 3 notebooks arrive as an *update*.

```bash
uv run python -m zipfile -e survey-statistics-day3-update.zip ..
```

<p class="after-command">The same way as yesterday's: copy it <b>into</b> your <code>survey-statistics</code> folder, run this there, refresh the list.</p>

Note:
Skip it if you have the full course zip.

---

## Day 3, *in order*.

<div class="two-column">
<div class="column">
<div class="column-header">Morning</div>
<ol class="in-order">
<li><b>Post-test</b>, day 2</li>
<li><b>Pre-test</b>, day 3</li>
<li>Tour: module 8 · check-in</li>
<li>Problem 8</li>
<li>Tour: module 9 · check-in</li>
<li>Problem 9</li>
<li><b>Post-test</b>, day 3</li>
</ol>
</div>
<div class="column">
<div class="column-header">Afternoon</div>
<ol class="in-order">
<li>The advanced pick: Problems 10, 11, 12</li>
<li>The finale: build it</li>
<li>The finale: presentations</li>
<li>Closing</li>
</ol>
</div>
</div>

Note:
The order, adapted after day 1. Breaks and lunch as usual.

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
Passphrase, then the room view, one question at a time.

---

## Day 3 pre-test: nobody expects you to know these *yet*.

<bnhr-timer minutes="10" extra="3"></bnhr-timer>

<div class="qr-pair">
<div class="qr-col"><img class="qr" src="img/qr/day3-1-pre-test.svg" alt="QR code for the Day 3 pre-test"><p class="qr-caption"><b>The test</b><span class="nw">bnhr.xyz/</span><wbr><span class="nw">quizzes/</span><wbr><span class="nw">python-survey-statistics/</span><wbr><span class="nw">day3-test/</span><wbr><span class="nw">pre/</span></p></div>
</div>

Note:
Day 3: Anomalies by rule and by statistics, Anomalies with machine learning (pre-test). Scan the code, answer and submit, then hand the file it downloads to the training assistant. T starts the timer.

---

## Today, you *detect* what needs a second look.

<div class="steps" style="--n: 3">
<div class="step"><div class="n">module 8</div><div class="name">By rule and by statistics</div><div class="what">Invalid, implausible, unusual; IQR, robust z, Hidiroglou-Berthelot; interviewer indicators.</div></div>
<div class="step"><div class="n">module 9</div><div class="name">With machine learning</div><div class="what">Isolation Forest, LOF and ECOD, judged against the rules; a classifier on past edits.</div></div>
<div class="step ours"><div class="n">finale</div><div class="name">Your group's question</div><div class="what">A new batch, in groups: check it, answer a client, present.</div></div>
</div>

<p class="steps-note">In <code>70_anomalies_rules.py</code> and <code>80_anomalies_ml.py</code>, then the lab's <code>finale</code> folder.</p>

Note:
Two modules, then the group finale. First, what is wrong and what is only unusual, found by rules and by statistics, within groups, and ranked into one review table. Then machine learning: three detectors on features from survey rows, judged against the defects we know and the rules you wrote, including when it adds nothing. Then a classifier trained on last round's edits. After the post-test, the group finale.

---

## Module 8. An outlier hides from the *mean*.

<div class="guess"><p class="guess-where">Section 2 · Outliers within groups, its first example</p><p class="guess-q"><b>Guess 1.</b> We make the long boat 300 meters instead of 30. What is its ordinary z-score now?</p><p class="guess-opts"><b>A</b> about 28 · <b>B</b> over 3 at last · <b>C</b> still under 3</p></div>

<div class="guess"><p class="guess-where">Section 2 · HB on the survey's weights</p><p class="guess-q"><b>Guess 2.</b> 4 households are flagged. We give size its full weight: exponent U from 0.5 to 1. How many now?</p><p class="guess-opts"><b>A</b> still 4 · <b>B</b> about 10 · <b>C</b> over 40</p></div>

Note:
The tour of module 8: why it matters, its setup cell, each section's example, then the live exercise. The room votes A, B, or C by a show of hands; then make the one change in the cell and let it run. The answers are on the facilitator guide.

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

## Problem 8. Which households go *back*?

<p class="problem-q">Which 30 households should we re-interview, and which 2 interviewers should we audit?</p>

<p class="problem-file"><code>problems/mp08-anomalies-by-statistics.py</code></p>

<ol class="do-steps">
<li>Type your name at the top: the box turns green.</li>
<li>Work through the questions; open <b>Still stuck?</b> when you need it.</li>
<li>Write your Explanation, in your own words.</li>
<li>Save, and upload to <code>mp-exercises</code> › your folder.</li>
</ol>

Note:
Read the question aloud, then let them work. Walk the room: send people to the Still stuck? box first, then to the primer pattern the question names. When the uploads are in, run them and show two or three on screen.

---

## Module 9. Unusual is not *wrong*.

<div class="guess"><p class="guess-where">Section 2 · Isolation Forest</p><p class="guess-q"><b>Guess 1.</b> We take the 40 highest scores instead of the 40 lowest. How many of them are large-scale?</p><p class="guess-opts"><b>A</b> 40 again · <b>B</b> about 3 · <b>C</b> 0</p></div>

<div class="guess"><p class="guess-where">Section 2 · Local Outlier Factor, the <code>n_neighbors</code> slider</p><p class="guess-q"><b>Guess 2.</b> With 20 neighbors, 6 of one interviewer's 30 made-up interviews are among the most unusual. With 40?</p><p class="guess-opts"><b>A</b> fewer than 6 · <b>B</b> 6 again · <b>C</b> more than 6</p></div>

Note:
The tour of module 9: why it matters, its setup cell, each section's example, then the live exercise. The room votes A, B, or C by a show of hands; then make the one change in the cell and let it run. The answers are on the facilitator guide.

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

## Problem 9. What the rules *missed*.

<p class="problem-q">Does machine learning find what the rules missed?</p>

<p class="problem-file"><code>problems/mp09-anomalies-by-machine-learning.py</code></p>

<ol class="do-steps">
<li>Type your name at the top: the box turns green.</li>
<li>Work through the questions; open <b>Still stuck?</b> when you need it.</li>
<li>Write your Explanation, in your own words.</li>
<li>Save, and upload to <code>mp-exercises</code> › your folder.</li>
</ol>

Note:
Read the question aloud, then let them work. Walk the room: send people to the Still stuck? box first, then to the primer pattern the question names. When the uploads are in, run them and show two or three on screen.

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
Passphrase, then the room view: the two hardest questions only, so the finale starts on time.

---

## The pick: each of you takes a *different* problem.

<p class="pick-list">Problems 10, 11, 12</p>

| In your group | Who takes what |
|:--|:--|
| 4 people | two on Problem 12 |
| 5 people | two on Problem 12, two on Problem 11 |
| 6 people | two on each |

Note:
Every group covers every problem. Two people on one problem sit side by side. Facilitators follow a problem, not a group: "Problem 10, hands up."

---

## Work, explain, then we go through it *together*.

<ol class="do-steps">
<li>Work on your problem, alone or with your pair.</li>
<li>Upload it to your own folder.</li>
<li><b>Teach-back:</b> explain it to your group, from your Explanation.</li>
<li>We go through each problem, and fix what we heard.</li>
</ol>

Note:
While groups explain, facilitators listen and note what is misunderstood; that is what our turn fixes.

---

## The finale: a new batch, and a client for *your group*.

<div class="rows">
<div><b>The data</b><span>batch 2 of the same survey: new households, new interviewers, nobody has looked at it yet</span></div>
<div><b>Your brief</b><span>each group gets its own, A to E: a client with a real question</span></div>
<div><b>Q1, every group</b><span>check the batch first: which households go back, which 2 interviewers to audit</span></div>
<div><b>Then</b><span>answer the client, with the survey's weights and design</span></div>
</div>

Note:
We give each group its letter now. The briefs are harder than the problems, and that is on purpose: split the work, and use the folded hints when you are stuck. Q1 feeds every other question, so start it at once. After the presentations, the field team's findings show how many of your households were really wrong.

---

## The finale arrives as a *zip*.

```bash
uv run python -m zipfile -e survey-stats-finale.zip .
```

<p class="after-command">Copy it <b>into</b> your <code>survey-stats-lab</code> folder, run this there, refresh the list. It adds <code>finale/</code> and <code>data/batch2/</code>.</p>

Note:
Mind the single dot at the end: the zip goes into the lab folder itself, not beside it. It overwrites nothing. If the list in marimo does not show the finale folder, refresh it.

---

## Build it as a group, then hand it *in*.

<ol class="do-steps">
<li>Open your letter's notebook in <code>finale/</code>. Type your group's name and members: the box turns green.</li>
<li>Split the work: one or two on Q1, the others on Q2 to Q4.</li>
<li>Fill in the briefing at the end, and run it.</li>
<li>Upload the notebook, <code>review_list.csv</code> and <code>interviewers.csv</code> to <code>capstone-finale</code> › your group's folder.</li>
</ol>

Note:
Take your break inside the build, when it suits your group. Upload before the presentations start: we open each group's work from its folder.

---

## Each group presents, in *5 to 7 minutes*.

<div class="rows">
<div><b>The briefing</b><span>six slides, in the notebook: open it full screen</span></div>
<div><b>One laptop</b><span>per group, on the projector in turn</span></div>
<div><b>Your code</b><span>follows by itself after Thank you, one slide per question, if someone asks</span></div>
</div>

Note:
Keep the stop firm. Ask each group one question: what did your check change?

---

## What the field team *found*.

<div class="rows">
<div><b>Your review list</b><span>how many of your 30 households were really wrong</span></div>
<div><b>Your audit</b><span>did you name the two interviewers who made up interviews?</span></div>
<div><b>Your answer</b><span>how close it came to the truth for the whole population</span></div>
</div>

Note:
We run the scorer on every group's files and show its table here. Read the misses as kindly as the hits: an error nobody found is what the next batch's checks are for.

---

<!-- .slide: class="section-slide" -->
<span class="section-label">Python for Survey Statistics</span>

# Humayo kayo<br>at magpaka-<br>*open-source*.
