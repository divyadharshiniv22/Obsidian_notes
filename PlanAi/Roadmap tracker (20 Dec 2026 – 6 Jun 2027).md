---
tags:
  - roadmap
  - planai
start: 2026-12-20
end: 2027-06-06
---

# AI career roadmap: 20 Dec 2026 to 6 Jun 2027

Daily tracker for [[PlanAi/Personalized 6-month technical AI career roadmap|the 6-month plan]], re-dated to start tomorrow. Content is unchanged; every date moved forward by exactly one week (the plan's own catch-up rule 3), so weekdays stay 2 × 1 h and weekends stay 2 × 2 h.

> [!info] How to use this note
> - Tick each block when it is done. Unfinished? Move it to a named slot (catch-up rules at the bottom).
> - Each block: first 10 min revise last notes, last 5 min write 3 lines in your learning log.
> - Every Sunday: tick the weekly checklist, check the coming week's assignment and Friday questions.

| Month | Weeks | Dates | Theme |
| --- | --- | --- | --- |
| 1 | 1–4 | 21 Dec 2026 – 17 Jan 2027 | Restart and foundations |
| 2 | 5–8 | 18 Jan 2027 – 14 Feb 2027 | Data, ML start, RAG; Project 1 ships |
| 3 | 9–12 | 15 Feb 2027 – 14 Mar 2027 | ML core and LLM evaluation; Project 2 MVP |
| 4 | 13–16 | 15 Mar 2027 – 11 Apr 2027 | Deep learning and engineering; Project 2 v1.0; Project 3 starts |
| 5 | 17–20 | 12 Apr 2027 – 9 May 2027 | Computer vision and agents; Project 3 ships |
| 6 | 21–24 | 10 May 2027 – 6 Jun 2027 | Polish, AI system design, interview intensive |

| Milestone | New date |
| --- | --- |
| HackerRank Python (Basic) + SQL (Basic) | Sat 16 Jan 2027 (Week 4) |
| P1 LabelLens v1.0 | Sat 6 Feb 2027 (Week 7) |
| HackerRank SQL (Intermediate) | Fri 12 Feb 2027 (Week 8) |
| P2 GuideBot MVP v0.9 | Sun 7 Mar 2027 (Week 11) |
| HackerRank Problem Solving (Basic) | Sat 13 Mar 2027 (Week 12) |
| P2 GuideBot v1.0 | Thu 25 Mar 2027 (Week 14) |
| P3 DriveSight v1.0 | Sat 8 May 2027 (Week 20) |
| Final assessment | Sun 6 Jun 2027 (Week 24) |

## Day 0 · Sun 20 Dec 2026 · Kickoff (4 h)

- [ ] **Setup** (2 h): Read Sections 1–4 of the plan once; pick your fixed clock times (e.g. weekdays 8–10 pm, weekends 9–11 am and 5–7 pm); check Python 3, VS Code and Git are installed; log in to KodeKloud, HackerRank and LeetCode; create the GitHub repo `ai-learning-log`
- [ ] **Tracker + GenAI warm-up** (2 h): Make the tracking spreadsheet (week, hours, blocks done, assignment passed, DSA count, SQL count, test %, mock /20, applications, interview calls, notes); re-read your Karpathy notes in [[Deep Dive into LLMs like ChatGPT/Deep Dive into LLMs like ChatGPT|Deep Dive into LLMs like ChatGPT]] (you stopped at Tokenization) so Monday continues from there

## Month 1 · Weeks 1–4 · 21 Dec 2026 – 17 Jan 2027: Restart and foundations

**Goal:** Python and SQL back to interview level, first LLM programs, Project 1 started, bridge-role applications started.

### Week 1 · Mon 21 Dec – Sun 27 Dec · Restart: diagnose Python and SQL, first LLM calls

> [!warning] Festival week: Christmas (Fri 25 Dec). 15 hours is acceptable; drop revision/DSA blocks first, never the project milestone or the Sunday mock.

> [!todo] Assignment: LLM response rater v0: send 10 prompts to Gemini and a local Ollama model; rate each answer with your own rubric (accuracy, relevance, guideline compliance)
> **Deliverable:** `ai-learning-log/week01`: script, `responses.json`, `ratings.csv`, 5-line findings
> **Done when:** 20 answers saved; every rating has a one-line reason; the script runs with one command

**Friday questions:** Tell me about yourself · Explain your Innodata work · What is an LLM? · What is a token? · List vs tuple  
**Coding focus:** Arrays & hashing; SQL SELECT

#### Mon 21 Dec
- [ ] **Python** (1 h): Diagnostic: solve 4 easy HackerRank Python problems in 45 min; list your weak areas
- [ ] **GenAI** (1 h): Karpathy 'Deep Dive into LLMs', first 60 min (data, tokens); continue your notes in [[Deep Dive into LLMs like ChatGPT/Deep Dive into LLMs like ChatGPT|Deep Dive into LLMs like ChatGPT]]

#### Tue 22 Dec
- [ ] **SQL** (1 h): Install PostgreSQL; LeetCode SQL 50 'Select' section (5 problems)
- [ ] **GenAI** (1 h): Karpathy Deep Dive, next 60 min (training, inference, base vs assistant model)

#### Wed 23 Dec
- [ ] **Python** (1 h): Revise strings, lists, dicts, sets, comprehensions: 8 small exercises from your weak areas
- [ ] **Git & Linux** (1 h): KodeKloud GIT for Beginners: intro, init, add, commit, log (with labs)

#### Thu 24 Dec
- [ ] **SQL** (1 h): SQL 50 'Basic Joins': first 4 problems
- [ ] **GenAI** (1 h): Get a Gemini API key and install Ollama; first Python call to each

#### Fri 25 Dec
- [ ] **DSA** (1 h): NeetCode Arrays & Hashing: Contains Duplicate, Valid Anagram, Two Sum
- [ ] **Interview & career** (1 h): Write 'Tell me about yourself' v1 (8 sentences); record 3 takes on your phone

#### Sat 26 Dec
- [ ] **Git & Linux** (2 h): KodeKloud Crash Course: Linux for Absolute Beginners; set up VS Code, venv, Git config, SSH key, GitHub profile
- [ ] **Python** (2 h): Functions, `*args`/`**kwargs`, lambda, sorting with key; script that reads a JSON file and prints counts

#### Sun 27 Dec
- [ ] **GenAI** (2 h): Assignment 1: LLM response rater v0 (10 prompts, 2 models, your rubric ratings in CSV)
- [ ] **Interview & career** (2 h): Weekly test 1 + mock: self-intro and Innodata story; plan Week 2

**Week 1 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Learning log updated; next week planned

### Week 2 · Mon 28 Dec – Sun 3 Jan · Files, OOP and prompting; Project 1 starts

> [!warning] Festival week: New Year's Day (Fri 1 Jan). 15 hours is acceptable; drop revision/DSA blocks first, never the project milestone or the Sunday mock.

> [!todo] Assignment: `BoundingBox` class + P1 M1 `stats` command
> **Deliverable:** `labellens`: models, CLI, histogram image
> **Done when:** `labellens stats` prints images, boxes and boxes per class for COCO and YOLO files

**Friday questions:** Explain your NVIDIA work · What is temperature? · What is a hallucination and how do you reduce it? · Class vs object · INNER vs LEFT JOIN  
**Coding focus:** Arrays & hashing; SQL joins

#### Mon 28 Dec
- [ ] **Python** (1 h): Files (CSV/JSON), exceptions, `with`; load a COCO annotation file and count images and boxes
- [ ] **GenAI** (1 h): Prompting basics: system instructions, few-shot examples, output format (Gemini prompting guide)

#### Tue 29 Dec
- [ ] **SQL** (1 h): SQL 50 'Basic Joins': remaining problems
- [ ] **GenAI** (1 h): Structured output: JSON checked by a Pydantic model (Gemini structured output docs)

#### Wed 30 Dec
- [ ] **Python** (1 h): OOP: classes, `__init__`, methods, `@dataclass`; write a BoundingBox class with area() and iou()
- [ ] **Project** (1 h): P1 setup: repo 'labellens', folders, README skeleton, requirements; download the dataset export

#### Thu 31 Dec
- [ ] **SQL** (1 h): SQL 50 'Basic Aggregate Functions': 4 problems
- [ ] **GenAI** (1 h): Mini eval: zero-shot vs few-shot on 10 test cases; record accuracy in a table

#### Fri 1 Jan
- [ ] **DSA** (1 h): Arrays & Hashing: Group Anagrams, Top K Frequent Elements
- [ ] **Interview & career** (1 h): Write and record your Innodata and NVIDIA explanation scripts

#### Sat 2 Jan
- [ ] **Project** (2 h): P1 M1: parse COCO JSON into dataclasses; 'stats' command (images, boxes, boxes per class)
- [ ] **Git & Linux** (2 h): KodeKloud Git: branches, merge, remotes, push; feature branch + pull request on P1

#### Sun 3 Jan
- [ ] **Project** (2 h): P1 M1: YOLO txt parser + box-size histogram (matplotlib); clean commits
- [ ] **Interview & career** (2 h): Weekly test 2 + mock: self-intro + both experience stories; plan Week 3

**Week 2 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Learning log updated; next week planned

### Week 3 · Mon 4 Jan – Sun 10 Jan · Python depth, LangChain basics, first applications

> [!todo] Assignment: P1 M2 validation rules + first tests
> **Deliverable:** `labellens`: validators, `issues.csv`, 5 tests
> **Done when:** All 6 rules catch errors you planted on purpose; tests pass

**Friday questions:** Why move from annotation to development? · Generator · Decorator · WHERE vs HAVING · What is LangChain for?  
**Coding focus:** Two pointers; CTEs

#### Mon 4 Jan
- [ ] **Python** (1 h): Iterators, generators (`yield`), decorators; write a `@timer` decorator
- [ ] **GenAI** (1 h): LangChain quickstart: chat models, messages, prompt templates

#### Tue 5 Jan
- [ ] **SQL** (1 h): CTEs and CASE WHEN; SQL 50 'Sorting and Grouping': 3 problems
- [ ] **GenAI** (1 h): LangChain structured output; rebuild your rubric grader with LangChain

#### Wed 6 Jan
- [ ] **Python** (1 h): Type hints, context managers; pytest basics: 5 tests for BoundingBox
- [ ] **Project** (1 h): P1 M2: rules part 1: box outside image, zero area, tiny box

#### Thu 7 Jan
- [ ] **SQL** (1 h): SQL 50 'Advanced Select and Joins': 3 problems
- [ ] **GenAI** (1 h): Same chain with a local Ollama model; compare speed and quality in 5 lines

#### Fri 8 Jan
- [ ] **DSA** (1 h): Two Pointers: Valid Palindrome, Two Sum II, 3Sum
- [ ] **Interview & career** (1 h): Speak answers to 5 LLM-basics questions; apply to 3 bridge roles

#### Sat 9 Jan
- [ ] **Project** (2 h): P1 M2: rules part 2: duplicate boxes (IoU > 0.9), unknown class, image with no labels; issues CSV
- [ ] **Interview & career** (2 h): Resume v1 + LinkedIn headline and About; shortlist 10 bridge roles

#### Sun 10 Jan
- [ ] **Python** (2 h): Mixed practice: 10 HackerRank Python problems (certificate preparation)
- [ ] **Interview & career** (2 h): Weekly test 3 + mock; plan Week 4

**Week 3 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 4 · Mon 11 Jan – Sun 17 Jan · Window functions, FastAPI revision, first certificates

> [!warning] Festival week: Pongal (around Thu 14 – Fri 15 Jan). 15 hours is acceptable; drop revision/DSA blocks first, never the project milestone or the Sunday mock. Both HackerRank certificates (Sat 16, Sun 17) come straight after the festival. Do the Sun 10 Jan Python practice seriously, and move a test by one week if you need to.

> [!todo] Assignment: `POST /rate` FastAPI endpoint for your LLM grader; P1 conversion + test suite
> **Deliverable:** `week04` folder; `labellens` tests
> **Done when:** API returns valid JSON for 5 sample requests; 15+ tests pass; Python (Basic) and SQL (Basic) certificates on your profile

**Friday questions:** REST API, GET vs POST · Why FastAPI and Pydantic? · Window function · ROW\_NUMBER vs RANK vs DENSE\_RANK · Mutable vs immutable  
**Coding focus:** Sliding window; window functions

#### Mon 11 Jan
- [ ] **Python** (1 h): collections (Counter, defaultdict, deque) and the logging module
- [ ] **GenAI** (1 h): Tokens, context window, temperature, streaming, retries and timeouts; handle a rate-limit error

#### Tue 12 Jan
- [ ] **SQL** (1 h): Window functions 1: ROW\_NUMBER, RANK, DENSE\_RANK (PostgreSQL tutorial + techTFQ video)
- [ ] **FastAPI** (1 h): FastAPI revision: first steps, path and query parameters, request body with Pydantic

#### Wed 13 Jan
- [ ] **SQL** (1 h): Window functions 2: LAG, LEAD, running totals; 3 practice problems
- [ ] **Project** (1 h): P1 M3: IoU utility + COCO to YOLO conversion (and back)

#### Thu 14 Jan
- [ ] **FastAPI** (1 h): FastAPI: response models, error handling, tests with TestClient
- [ ] **GenAI** (1 h): Assignment: POST /rate endpoint that calls your LLM grader and returns JSON

#### Fri 15 Jan
- [ ] **DSA** (1 h): Sliding Window: Best Time to Buy and Sell Stock, Longest Substring Without Repeating Characters
- [ ] **Interview & career** (1 h): Speak 5 Python interview answers; apply to 3 roles

#### Sat 16 Jan
- [ ] **Python** (2 h): Take the HackerRank Python (Basic) certificate test (90 min); review mistakes
- [ ] **Project** (2 h): P1 M3: pytest suite (15+ tests), package structure, CLI with argparse

#### Sun 17 Jan
- [ ] **SQL** (2 h): Take the HackerRank SQL (Basic) certificate; then SQL 50 ranking problems
- [ ] **Interview & career** (2 h): Month 1 assessment + 30-min technical mock + Month 1 review

**Week 4 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

> [!success] Month 1 gate (Sun 17 Jan)
> HackerRank Python (Basic) and SQL (Basic) passed; weekly tests ≥ 70%; 6+ applications sent

## Month 2 · Weeks 5–8 · 18 Jan 2027 – 14 Feb 2027: Data, ML start, RAG; Project 1 ships

**Goal:** ML basics and RAG understood and coded; Project 1 v1.0 on GitHub.

### Week 5 · Mon 18 Jan – Sun 24 Jan · NumPy and pandas, ML start, embeddings

> [!todo] Assignment: Semantic search over 50 sentences; P1 "annotator B" generator + precision, recall, F1
> **Deliverable:** `week05`; `labellens` agreement module
> **Done when:** Top-3 results make sense for 10 test queries; agreement numbers match a hand check on 3 images

**Friday questions:** Supervised vs unsupervised · Regression vs classification · Gradient descent · Embedding · Cosine similarity  
**Coding focus:** Stack; window functions

#### Mon 18 Jan
- [ ] **Machine learning** (1 h): MLCC Linear regression: model, loss, gradient descent (lessons + interactive)
- [ ] **GenAI** (1 h): Embeddings and cosine similarity; sentence-transformers quickstart: embed 20 sentences

#### Tue 19 Jan
- [ ] **Data (NumPy/pandas)** (1 h): NumPy basics: arrays, shapes, broadcasting, vectorization
- [ ] **GenAI** (1 h): Semantic search: top-3 retrieval over 50 guideline-style sentences

#### Wed 20 Jan
- [ ] **DSA** (1 h): Stack: Valid Parentheses, Min Stack
- [ ] **Project** (1 h): P1 M4: script that creates 'annotator B' labels (jitter, drop, wrong class)

#### Thu 21 Jan
- [ ] **Machine learning** (1 h): MLCC Linear regression: learning rate, batch size, epochs + programming exercise
- [ ] **GenAI** (1 h): Chroma: persistent collection, add documents with metadata, query

#### Fri 22 Jan
- [ ] **SQL** (1 h): 2 window-function problems + design tables for annotation tasks
- [ ] **Interview & career** (1 h): Speak 5 ML-basics answers; apply to 3 roles

#### Sat 23 Jan
- [ ] **Project** (2 h): P1 M4: match boxes by IoU; precision, recall and F1 of annotator B vs A; class agreement
- [ ] **Data (NumPy/pandas)** (2 h): Kaggle Pandas course lessons 1–3; load the P1 issues CSV into pandas

#### Sun 24 Jan
- [ ] **Machine learning** (2 h): Lab: linear regression with scikit-learn (California housing); MAE and MSE; plot predictions
- [ ] **Interview & career** (2 h): Weekly test 5 + mock; plan Week 6

**Week 5 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 6 · Mon 25 Jan – Sun 31 Jan · Classification metrics; RAG from scratch

> [!warning] Festival week: Republic Day (Tue 26 Jan). 15 hours is acceptable; drop revision/DSA blocks first, never the project milestone or the Sunday mock.

> [!todo] Assignment: RAG from scratch (no framework) with citations; P1 SQLite reports
> **Deliverable:** `week06`; `labellens` report queries
> **Done when:** Answers cite their source; it says "I don't know" for 3 out-of-scope questions; 5 SQL reports run

**Friday questions:** Precision vs recall · Confusion matrix · ROC-AUC · What is RAG? · How do you choose chunk size?  
**Coding focus:** Stack; joins + windows

#### Mon 25 Jan
- [ ] **Machine learning** (1 h): MLCC Logistic regression: sigmoid, log loss
- [ ] **GenAI** (1 h): Chunking: fixed size vs paragraph vs recursive; pros and cons

#### Tue 26 Jan
- [ ] **Data (NumPy/pandas)** (1 h): Kaggle Pandas lessons 4–6: grouping, data types, renaming and combining
- [ ] **GenAI** (1 h): RAG from scratch part 1: load 5 docs, chunk, embed, store in Chroma

#### Wed 27 Jan
- [ ] **DSA** (1 h): Stack: Evaluate Reverse Polish Notation, Daily Temperatures
- [ ] **Project** (1 h): P1 M4: Cohen's kappa for class labels; agreement summary

#### Thu 28 Jan
- [ ] **Machine learning** (1 h): MLCC Classification: threshold, confusion matrix, precision, recall, F1, ROC and AUC
- [ ] **GenAI** (1 h): RAG from scratch part 2: retrieve top-k, prompt with context, answer with sources

#### Fri 29 Jan
- [ ] **SQL** (1 h): 2 medium problems (joins + window functions)
- [ ] **Interview & career** (1 h): Speak metric answers (precision vs recall with a pedestrian example); apply to 3 roles

#### Sat 30 Jan
- [ ] **Project** (2 h): P1 M5: store issues and agreement results in SQLite; write 5 SQL report queries
- [ ] **Machine learning** (2 h): Lab: logistic regression classifier + confusion matrix + classification report

#### Sun 31 Jan
- [ ] **GenAI** (2 h): Assignment: improve your RAG: citations, 'I don't know' answers, test 10 questions
- [ ] **Interview & career** (2 h): Weekly test 6 + mock; plan Week 7

**Week 6 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 7 · Mon 1 Feb – Sun 7 Feb · Data preparation and overfitting; LangChain RAG; Project 1 v1.0

> [!todo] Assignment: Retrieval mini-eval; P1 v1.0 with API and README
> **Deliverable:** `week07`; `labellens` tag v1.0
> **Done when:** Hit rate@3 reported for 15 questions; `POST /validate` works from a fresh clone using only the README

**Friday questions:** Explain Project 1 (2 min) · Overfitting · Train/validation/test · One-hot encoding · IoU  
**Coding focus:** Binary search; interview SQL

#### Mon 1 Feb
- [ ] **Machine learning** (1 h): MLCC Working with numerical data + categorical data (scaling, one-hot encoding)
- [ ] **GenAI** (1 h): LangChain RAG tutorial: loaders, text splitters, vector store retriever

#### Tue 2 Feb
- [ ] **Data (NumPy/pandas)** (1 h): matplotlib for reports: bar, histogram, scatter; save figures
- [ ] **FastAPI** (1 h): FastAPI file upload (UploadFile) for P1

#### Wed 3 Feb
- [ ] **DSA** (1 h): Binary Search: Binary Search, Search a 2D Matrix
- [ ] **Project** (1 h): P1 M6: FastAPI endpoints POST /validate and GET /health

#### Thu 4 Feb
- [ ] **Machine learning** (1 h): MLCC Datasets, generalization and overfitting: splits, overfitting, regularization idea
- [ ] **GenAI** (1 h): LangChain RAG: metadata filters, return sources; compare with your own version

#### Fri 5 Feb
- [ ] **SQL** (1 h): 2 interview-style problems + what an index is and why it helps
- [ ] **Interview & career** (1 h): Practise the 2-minute Project 1 story; apply to 3 roles

#### Sat 6 Feb
- [ ] **Project** (2 h): P1 M6: API tests, README (problem, features, diagram, how to run, sample output); tag v1.0
- [ ] **Machine learning** (2 h): Lab: decision tree depth vs validation error plot (overfitting demo)

#### Sun 7 Feb
- [ ] **GenAI** (2 h): Assignment: retrieval mini-eval: 15 questions, automatic hit rate @3
- [ ] **Interview & career** (2 h): Weekly test 7 + mock (Project 1 deep dive); plan Week 8

**Week 7 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 8 · Mon 8 Feb – Sun 14 Feb · scikit-learn workflow, evaluation basics; Project 2 starts

> [!todo] Assignment: Telco churn pipeline with 5-fold cross-validation; LLM-as-judge prompt; P2 ingestion
> **Deliverable:** `ml-practice`; `guidebot` ingestion
> **Done when:** Mean ± standard deviation of the CV score reported; judge agrees with you on at least 7 of 10 answers (or you explain why not); the Chroma store builds

**Friday questions:** How do you evaluate an LLM app? · LLM-as-judge risks · Cross-validation · Why scikit-learn pipelines? · SQL index  
**Coding focus:** Binary search; SQL certificate

#### Mon 8 Feb
- [ ] **Machine learning** (1 h): Kaggle Intro to ML: model validation, underfitting and overfitting, random forests
- [ ] **GenAI** (1 h): Read Hamel Husain 'Your AI Product Needs Evals'; notes on tests, human review, LLM-as-judge

#### Tue 9 Feb
- [ ] **Machine learning** (1 h): Kaggle Intermediate ML: pipelines + cross-validation
- [ ] **GenAI** (1 h): RAG metrics: hit rate, MRR, recall@k, faithfulness, answer relevancy; judge biases

#### Wed 10 Feb
- [ ] **DSA** (1 h): Binary Search: Koko Eating Bananas, Find Minimum in Rotated Sorted Array
- [ ] **Project** (1 h): P2 M1: collect public docs (nuScenes, nuImages, Waymo labeling specs) as markdown; repo 'guidebot'

#### Thu 11 Feb
- [ ] **Machine learning** (1 h): Lab: scikit-learn Pipeline on Telco churn (preprocessing + logistic regression + 5-fold CV)
- [ ] **GenAI** (1 h): LLM-as-judge prompt: 1–5 rubric, JSON output; test on 10 answers you rated yourself

#### Fri 12 Feb
- [ ] **SQL** (1 h): Take the HackerRank SQL (Intermediate) certificate (35 min); review
- [ ] **Interview & career** (1 h): Speak 'How do you evaluate an LLM app?'; apply to 3 bridge + 2 data-tooling roles

#### Sat 13 Feb
- [ ] **Project** (2 h): P2 M1: ingestion pipeline: load, clean, chunk (2 settings), embed, store in Chroma
- [ ] **Python** (2 h): `async`/`await` and `asyncio.gather` for parallel LLM calls (batch evaluation)

#### Sun 14 Feb
- [ ] **Project** (2 h): P2 M1: CLI 'guidebot search' that prints the top-3 chunks
- [ ] **Interview & career** (2 h): Month 2 assessment + full mock 1 (45 min: HR, Python, SQL, Project 1)

**Week 8 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

> [!success] Month 2 gate (Sun 14 Feb)
> SQL (Intermediate) passed; P1 tagged v1.0; mock 1 ≥ 12/20; 20+ applications in total

## Month 3 · Weeks 9–12 · 15 Feb 2027 – 14 Mar 2027: ML core and LLM evaluation; Project 2 MVP

**Goal:** classical ML complete; Project 2 built and measured; applications to AI evaluation and junior AI engineer roles started.

### Week 9 · Mon 15 Feb – Sun 21 Feb · Trees and ensembles; Project 2 retrieval and answers

> [!todo] Assignment: P2 cited answers + golden set (50 questions) + retrieval metrics
> **Deliverable:** `guidebot`: golden set, retrieval eval script
> **Done when:** Hit rate@k and MRR table for 2 chunk settings

**Friday questions:** How does a decision tree split? · Random forest vs boosting · Vector database · Making RAG say "I don't know" · Second-highest salary (SQL)  
**Coding focus:** Trees (DFS)

#### Mon 15 Feb
- [ ] **Machine learning** (1 h): StatQuest: Decision Trees and Gini impurity
- [ ] **GenAI** (1 h): DeepEval RAG quickstart: install, set a judge model (local or Gemini), run 1 test case

#### Tue 16 Feb
- [ ] **Machine learning** (1 h): StatQuest: Random Forests; Kaggle Intermediate ML XGBoost lesson
- [ ] **Project** (1 h): P2 M2: retrieval function; compare k = 3 and k = 5

#### Wed 17 Feb
- [ ] **DSA** (1 h): Trees: Maximum Depth of Binary Tree, Invert Binary Tree
- [ ] **Project** (1 h): P2 M2: answer generation with citations (LangChain + Ollama or Gemini)

#### Thu 18 Feb
- [ ] **Machine learning** (1 h): Lab: Telco churn: random forest and XGBoost vs logistic regression (ROC-AUC, F1)
- [ ] **GenAI** (1 h): Grounded-answer prompt + refusal when the answer is not in the context; test 10 questions

#### Fri 19 Feb
- [ ] **DSA** (1 h): Trees: Same Tree, Subtree of Another Tree
- [ ] **Interview & career** (1 h): Speak tree and ensemble answers; apply to 3 roles

#### Sat 20 Feb
- [ ] **Project** (2 h): P2 M3: golden dataset: 40 Q&A pairs from the docs + 10 unanswerable questions
- [ ] **Machine learning** (2 h): ML mini-project start (repo 'ml-practice'): Telco EDA, baseline, metric choice

#### Sun 21 Feb
- [ ] **Project** (2 h): P2 M3: retrieval eval script: hit rate@k and MRR for 2 chunk settings
- [ ] **Interview & career** (2 h): Weekly test 9 + mock; plan Week 10

**Week 9 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 10 · Mon 22 Feb – Sun 28 Feb · Unsupervised basics, regularization; Project 2 answer evaluation

> [!todo] Assignment: P2 answer evaluation: DeepEval scores + your 30 ratings + judge agreement
> **Deliverable:** `guidebot`: answer eval script, results folder
> **Done when:** Faithfulness and relevancy saved; % agreement and Cohen's kappa reported; best setting chosen with evidence

**Friday questions:** Bias–variance · L1 vs L2 · K-means · Design a document Q&A bot · How did you check your LLM judge?  
**Coding focus:** Trees (BFS); timed SQL

#### Mon 22 Feb
- [ ] **Machine learning** (1 h): StatQuest: K-means clustering and PCA (main ideas)
- [ ] **GenAI** (1 h): DeepEval metrics: faithfulness, answer relevancy, contextual precision and recall; G-Eval rubric

#### Tue 23 Feb
- [ ] **Machine learning** (1 h): StatQuest: bias and variance; Ridge (L2) and Lasso (L1) regularization
- [ ] **Project** (1 h): P2 M4: run DeepEval on the 40 golden questions; save scores

#### Wed 24 Feb
- [ ] **DSA** (1 h): Trees: Level Order Traversal (BFS), Lowest Common Ancestor of a BST
- [ ] **Project** (1 h): P2 M4: rate 30 answers yourself with your Innodata-style rubric

#### Thu 25 Feb
- [ ] **Machine learning** (1 h): Lab: class imbalance: class weights, threshold tuning, precision-recall curve
- [ ] **GenAI** (1 h): Judge check: % agreement and Cohen's kappa between you and the LLM judge; read Hamel's LLM-judge post

#### Fri 26 Feb
- [ ] **SQL** (1 h): 2 medium problems, timed (30 min)
- [ ] **Interview & career** (1 h): Speak 'Design a document Q&A bot'; apply to 3 roles

#### Sat 27 Feb
- [ ] **Project** (2 h): P2 M4: experiment table: 3 settings (chunk size, k, hybrid BM25 + vector); pick the best with evidence
- [ ] **Machine learning** (2 h): Mini-project: pipeline, cross-validation, model comparison table

#### Sun 28 Feb
- [ ] **Project** (2 h): P2: README 'Evaluation results' section with tables and failure examples
- [ ] **Interview & career** (2 h): Weekly test 10 + mock; plan Week 11

**Week 10 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 11 · Mon 1 Mar – Sun 7 Mar · ML mini-project done; Project 2 MVP; AI-evaluation applications start

> [!todo] Assignment: P2 MVP (API + Gradio + tests); ML mini-project finished
> **Deliverable:** `guidebot` v0.9; `ml-practice` README
> **Done when:** 2-minute demo video; tests pass; the README explains why you chose your metric

**Friday questions:** Imbalanced data · Feature importance · Explain the ML mini-project · Prompt injection · Guardrails  
**Coding focus:** Heap

#### Mon 1 Mar
- [ ] **Machine learning** (1 h): Feature importance and permutation importance; explain a model in simple words
- [ ] **GenAI** (1 h): Guardrails basics: prompt-injection tests, PII masking idea, refusal policy

#### Tue 2 Mar
- [ ] **Machine learning** (1 h): Mini-project: final model, save with joblib, prediction script
- [ ] **Project** (1 h): P2 M5: FastAPI backend: POST /ask, POST /ingest, GET /health

#### Wed 3 Mar
- [ ] **DSA** (1 h): Heap: Kth Largest Element in an Array, Last Stone Weight (heapq)
- [ ] **Project** (1 h): P2 M5: Gradio UI (question box, answer, sources)

#### Thu 4 Mar
- [ ] **Machine learning** (1 h): Mini-project README: problem, data, metric choice, results, limits
- [ ] **GenAI** (1 h): Add 10 prompt-injection and tricky questions to the golden set; measure

#### Fri 5 Mar
- [ ] **DSA** (1 h): Heap: K Closest Points to Origin; redo 3 old problems
- [ ] **Interview & career** (1 h): Practise the ML mini-project story; apply to 3 bridge + 3 AI-evaluation roles

#### Sat 6 Mar
- [ ] **Project** (2 h): P2 M5: pytest tests for the API + 5 DeepEval tests run with pytest
- [ ] **Machine learning** (2 h): Mini-project polish and push; write 5 interview Q&As about it

#### Sun 7 Mar
- [ ] **Project** (2 h): P2: record a 2-minute demo video; update README; tag v0.9 (MVP)
- [ ] **Interview & career** (2 h): Weekly test 11 + mock; plan Week 12

**Week 11 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 12 · Mon 8 Mar – Sun 14 Mar · Neural network basics, Docker; junior AI engineer applications start

> [!todo] Assignment: Docker Compose for P2; Docker for P1; Problem Solving (Basic) certificate
> **Deliverable:** `docker-compose.yml`, Dockerfiles
> **Done when:** `docker compose up` works on another computer (ask a friend to try)

**Friday questions:** Neural network · Why activation functions? · Backpropagation · Docker image vs container · Self-intro v2 with projects  
**Coding focus:** Mixed (certificate)

#### Mon 8 Mar
- [ ] **Machine learning** (1 h): MLCC Neural networks: nodes, hidden layers, activation functions
- [ ] **Engineering** (1 h): KodeKloud Docker course: images, containers, run, ports, volumes

#### Tue 9 Mar
- [ ] **Machine learning** (1 h): 3Blue1Brown neural networks, chapters 1–2 (structure, gradient descent)
- [ ] **Project** (1 h): P2: Dockerfile for the API; run it locally

#### Wed 10 Mar
- [ ] **DSA** (1 h): Timed practice: 3 mixed problems (certificate preparation)
- [ ] **Engineering** (1 h): Docker: Dockerfile best practices, `.dockerignore`, env variables, docker compose

#### Thu 11 Mar
- [ ] **Machine learning** (1 h): 3Blue1Brown chapters 3–4 (backpropagation intuition)
- [ ] **Project** (1 h): P2: docker compose (API + Chroma volume + model settings in .env)

#### Fri 12 Mar
- [ ] **SQL** (1 h): Mixed review: 3 problems
- [ ] **Interview & career** (1 h): Resume v2 (P1, P2, certificates); apply to 5 junior AI engineer or GenAI roles

#### Sat 13 Mar
- [ ] **DSA** (2 h): Take the HackerRank Problem Solving (Basic) certificate; review
- [ ] **Project** (2 h): P1 in Docker too; fix README run steps for both projects

#### Sun 14 Mar
- [ ] **Revision** (2 h): Revision: ML (Month 3 concepts, flash review)
- [ ] **Interview & career** (2 h): Month 3 assessment + full mock 2 (60 min: technical, Project 2 deep dive, HR)

**Week 12 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

> [!success] Month 3 gate (Sun 14 Mar)
> Problem Solving (Basic) passed; mock 2 ≥ 14/20; applying to AI evaluation and junior AI engineer roles; 37+ applications

## Month 4 · Weeks 13–16 · 15 Mar 2027 – 11 Apr 2027: Deep learning and engineering; Project 2 v1.0; Project 3 starts

**Goal:** PyTorch training loop and CNNs understood; Project 2 released with CI; first detector trained.

### Week 13 · Mon 15 Mar – Sun 21 Mar · PyTorch basics; CI and logging

> [!todo] Assignment: CI for P1 and P2; first PyTorch model trained; P2 request logging
> **Deliverable:** `.github/workflows` in both repos; `week13`
> **Done when:** CI badge green; training loss goes down; the log table has 20 requests

**Friday questions:** Tensor · PyTorch training loop · Epoch, batch, learning rate · What is CI? · Keeping API keys secret  
**Coding focus:** Linked list

#### Mon 15 Mar
- [ ] **Deep learning** (1 h): PyTorch 'Learn the Basics': Quickstart + Tensors
- [ ] **Engineering** (1 h): GitHub Actions: workflow that runs ruff + pytest on every push (P1)

#### Tue 16 Mar
- [ ] **Deep learning** (1 h): learnpytorch.io 00 Fundamentals: tensors, shapes, device
- [ ] **Project** (1 h): P2: add GitHub Actions CI; status badge in README

#### Wed 17 Mar
- [ ] **DSA** (1 h): Linked List: Reverse Linked List, Merge Two Sorted Lists
- [ ] **Engineering** (1 h): Settings from environment variables (.env, pydantic-settings) in P2

#### Thu 18 Mar
- [ ] **Deep learning** (1 h): PyTorch: Datasets & DataLoaders, Build Model, Autograd
- [ ] **Project** (1 h): P2: log each request (question, retrieved IDs, latency, tokens) to SQLite

#### Fri 19 Mar
- [ ] **DSA** (1 h): Linked List: Linked List Cycle, Remove Nth Node From End
- [ ] **Interview & career** (1 h): Speak PyTorch and Docker answers; apply to 5 roles

#### Sat 20 Mar
- [ ] **Deep learning** (2 h): learnpytorch.io 01 Workflow: train a linear model end to end; save and load
- [ ] **Project** (2 h): P2: SQL analysis of the request log (slowest questions, most refusals)

#### Sun 21 Mar
- [ ] **Project** (2 h): P2 M6: online demo (free option if available) or recorded demo; final README
- [ ] **Interview & career** (2 h): Weekly test 13 + mock; plan Week 14

**Week 13 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 14 · Mon 22 Mar – Sun 28 Mar · Neural network classification; Project 2 v1.0

> [!todo] Assignment: P2 v1.0 release; CNN on FashionMNIST
> **Deliverable:** `guidebot` v1.0; `week14`
> **Done when:** v0.9 vs v1.0 metrics table; CNN test accuracy reported; LinkedIn post published

**Friday questions:** Cross-entropy · SGD vs Adam · Explain Project 2 (3 min) · What would you improve in Project 2? · Git merge vs rebase  
**Coding focus:** Mixed; SQL review

#### Mon 22 Mar
- [ ] **Deep learning** (1 h): learnpytorch.io 02 Classification: model, loss, optimizer, training loop
- [ ] **Engineering** (1 h): Code quality: ruff, basic type checks with mypy; refactor P2 modules

#### Tue 23 Mar
- [ ] **Deep learning** (1 h): Notes: activation functions, cross-entropy loss, SGD vs Adam
- [ ] **Project** (1 h): P2: final evaluation run; v0.9 vs v1.0 metrics table

#### Wed 24 Mar
- [ ] **DSA** (1 h): Mixed review: 2 medium problems, timed
- [ ] **Engineering** (1 h): Architecture diagrams for P1 and P2 READMEs

#### Thu 25 Mar
- [ ] **Deep learning** (1 h): learnpytorch.io 03 Computer vision part 1: FashionMNIST, DataLoader, baseline
- [ ] **Project** (1 h): P2: tag v1.0; short LinkedIn post with the demo video and what you learned

#### Fri 26 Mar
- [ ] **SQL** (1 h): Review set: 3 problems
- [ ] **Interview & career** (1 h): Practise the 3-minute Project 2 deep dive; apply to 5 roles

#### Sat 27 Mar
- [ ] **Deep learning** (2 h): learnpytorch.io 03 part 2: a small CNN (TinyVGG), train on CPU, evaluate
- [ ] **Project** (2 h): Buffer: fix issues found in mocks; pin repos; tidy commit history

#### Sun 28 Mar
- [ ] **Engineering** (2 h): Final engineering pass: P1 and P2 images build from scratch; CI green
- [ ] **Interview & career** (2 h): Weekly test 14 + mock; plan Week 15

**Week 14 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 15 · Mon 29 Mar – Sun 4 Apr · CNNs and transfer learning; Project 3 data

> [!todo] Assignment: Transfer-learning lab; P3 dataset QA with LabelLens; YOLO predictions on a video
> **Deliverable:** `week15`; `drivesight` data report
> **Done when:** The report lists the label issues found and what you fixed; output video saved

**Friday questions:** CNN · Convolution (your ECE link) · Transfer learning · Data augmentation · Classification vs detection vs segmentation  
**Coding focus:** Graphs (BFS/DFS)

#### Mon 29 Mar
- [ ] **Deep learning** (1 h): Convolution intuition (link to your ECE Signals and Systems); CNN explainer video
- [ ] **Computer vision** (1 h): OpenCV basics: read image and video, draw boxes, resize, color spaces

#### Tue 30 Mar
- [ ] **Deep learning** (1 h): learnpytorch.io 04 Custom datasets: ImageFolder, transforms, augmentation
- [ ] **Project** (1 h): P3 M1: download the Udacity Self Driving Car dataset (512x512, YOLO format); repo 'drivesight'

#### Wed 31 Mar
- [ ] **DSA** (1 h): Graphs (BFS/DFS): Number of Islands
- [ ] **Computer vision** (1 h): Annotation formats recap: YOLO txt, COCO JSON; the Ultralytics dataset YAML

#### Thu 1 Apr
- [ ] **Deep learning** (1 h): learnpytorch.io 06 Transfer learning: pretrained model, freeze layers, fine-tune
- [ ] **Project** (1 h): P3 M1: run LabelLens on the dataset; fix or drop broken labels; class report

#### Fri 2 Apr
- [ ] **DSA** (1 h): Graphs: Max Area of Island
- [ ] **Interview & career** (1 h): Speak CNN and transfer-learning answers; apply to 5 roles

#### Sat 3 Apr
- [ ] **Deep learning** (2 h): Lab: finish the learnpytorch 06 transfer-learning notebook on CPU or Kaggle
- [ ] **Project** (2 h): P3 M1: train/val/test split, dataset YAML, sample visualizations

#### Sun 4 Apr
- [ ] **Computer vision** (2 h): Ultralytics quickstart: run pretrained YOLO26n on 20 driving images and a dashcam video
- [ ] **Interview & career** (2 h): Weekly test 15 + mock; plan Week 16

**Week 15 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 16 · Mon 5 Apr – Sun 11 Apr · Transformer idea; detection metrics; first detector

> [!todo] Assignment: P3 baseline + first fine-tune
> **Deliverable:** `drivesight` results for run 1
> **Done when:** Table: zero-shot vs fine-tuned mAP50 and mAP50-95, per class

**Friday questions:** Attention (simple) · Fine-tuning vs RAG vs prompting · NMS · mAP50 vs mAP50-95 · LoRA (high level)  
**Coding focus:** Mixed; SQL review

#### Mon 5 Apr
- [ ] **Deep learning** (1 h): 3Blue1Brown transformer and attention chapters; notes in simple words
- [ ] **Computer vision** (1 h): Detection metrics: IoU, NMS, precision-recall curve, AP, mAP50 vs mAP50-95

#### Tue 6 Apr
- [ ] **Deep learning** (1 h): HF LLM Course chapter 1 (transformer models): skim + notes
- [ ] **Project** (1 h): P3 M2: zero-shot baseline: pretrained YOLO on your val set (COCO-overlap classes); mAP

#### Wed 7 Apr
- [ ] **DSA** (1 h): Mixed: 2 medium problems, timed
- [ ] **Computer vision** (1 h): Read Ultralytics Train mode + fine-tuning guide; choose image size, epochs, batch

#### Thu 8 Apr
- [ ] **Deep learning** (1 h): Notes: fine-tuning vs RAG vs prompting; LoRA at a high level
- [ ] **Project** (1 h): P3 M2: first fine-tune run (Kaggle free GPU, or CPU on a small subset)

#### Fri 9 Apr
- [ ] **SQL** (1 h): Review set: 3 problems
- [ ] **Interview & career** (1 h): Speak transformer and detection answers; apply to 5 roles; shortlist CV roles

#### Sat 10 Apr
- [ ] **Deep learning** (2 h): Write a 1-page 'training loop explained'; redo learnpytorch 02 exercise from memory
- [ ] **Project** (2 h): P3 M2: evaluate run 1: per-class AP, confusion matrix, PR curves

#### Sun 11 Apr
- [ ] **Revision** (2 h): Revision: deep learning and engineering (Month 4)
- [ ] **Interview & career** (2 h): Month 4 assessment + full mock 3 (ML, DL, Project 2)

**Week 16 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

> [!success] Month 4 gate (Sun 11 Apr)
> P2 v1.0 released with a LinkedIn post; mock 3 ≥ 14/20; 57+ applications

## Month 5 · Weeks 17–20 · 12 Apr 2027 – 9 May 2027: Computer vision and agents; Project 3 ships

**Goal:** a detector trained, analyzed and served; a small agent that uses your tools through MCP; CV-role applications started.

### Week 17 · Mon 12 Apr – Sun 18 Apr · Detector experiments; tool calling

> [!warning] Festival week: Tamil New Year (Wed 14 Apr). 15 hours is acceptable; drop revision/DSA blocks first, never the project milestone or the Sunday mock.

> [!todo] Assignment: Detector experiments + ONNX speed; agent with 2 tools
> **Deliverable:** `drivesight` experiments page; `guidebot` agent
> **Done when:** 3 runs compared in one table; ms per image on your CPU; the agent picks the right tool in 8 of 10 questions

**Friday questions:** Why small objects are hard · Class imbalance in detection · Tool calling · Faster CPU inference · An experiment you ran  
**Coding focus:** Intervals

#### Mon 12 Apr
- [ ] **Computer vision** (1 h): Augmentation for driving data: brightness, blur, mosaic; what helps small objects
- [ ] **GenAI** (1 h): Tool calling: define a function tool and let the model call it

#### Tue 13 Apr
- [ ] **Computer vision** (1 h): Ultralytics Val mode: metrics, confusion matrix, reading `results.csv`
- [ ] **Project** (1 h): P3 M3: experiment 2: image size 640 vs 512, more epochs; results table

#### Wed 14 Apr
- [ ] **DSA** (1 h): Intervals: Merge Intervals, Insert Interval
- [ ] **Project** (1 h): P3 M3: experiment 3: help the rare class (traffic lights)

#### Thu 15 Apr
- [ ] **Computer vision** (1 h): Small objects and class imbalance in detection: why traffic lights are hard
- [ ] **GenAI** (1 h): LangChain agent with 2 tools: a calculator and your GuideBot search

#### Fri 16 Apr
- [ ] **DSA** (1 h): Intervals: Non-overlapping Intervals; redo 2 old problems
- [ ] **Interview & career** (1 h): Speak IoU, NMS and mAP answers; apply to 5 AI + 3 CV roles

#### Sat 17 Apr
- [ ] **Project** (2 h): P3 M3: choose the best model; export to ONNX; measure CPU speed (ms per image)
- [ ] **GenAI** (2 h): Lab: agent answers 'Which guideline covers X?' by calling GuideBot; log tool calls

#### Sun 18 Apr
- [ ] **Computer vision** (2 h): Lab: FiftyOne quickstart: load val set + predictions; browse false positives and negatives
- [ ] **Interview & career** (2 h): Weekly test 17 + mock; plan Week 18

**Week 17 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 18 · Mon 19 Apr – Sun 25 Apr · Error analysis and label fixes; LangGraph; CV applications start

> [!todo] Assignment: Error analysis + label fixes + retrain; tracking video
> **Deliverable:** `drivesight` error-analysis page; `week18`
> **Done when:** 5 failure groups with example images; mAP before and after the label fixes; vehicle-count video

**Friday questions:** How label errors affect a model · How you found label mistakes · Tracking · LangGraph · A time you found a mistake in your own work  
**Coding focus:** Backtracking (light)

#### Mon 19 Apr
- [ ] **Computer vision** (1 h): FiftyOne 'Evaluating detections': `evaluate_detections`, TP/FP/FN per sample
- [ ] **GenAI** (1 h): LangGraph overview: state, nodes, edges; build a 3-node graph

#### Tue 20 Apr
- [ ] **Computer vision** (1 h): FiftyOne 'Finding detection mistakes': `compute_mistakenness`; likely label errors
- [ ] **Project** (1 h): P3 M4: error analysis: 5 failure groups with examples (small, occluded, dark, truncated, rare)

#### Wed 21 Apr
- [ ] **DSA** (1 h): Backtracking (light): Subsets, Combination Sum
- [ ] **Project** (1 h): P3 M4: fix 50 label errors found by mistakenness; retrain; compare mAP

#### Thu 22 Apr
- [ ] **Computer vision** (1 h): Tracking basics: Ultralytics track mode, IDs across frames, the MOTA idea
- [ ] **GenAI** (1 h): LangGraph agentic RAG tutorial (retrieve or answer directly)

#### Fri 23 Apr
- [ ] **SQL** (1 h): Review set: 3 problems
- [ ] **Interview & career** (1 h): Practise the data-quality story (label errors vs mAP); apply to 5 AI + 3 CV roles

#### Sat 24 Apr
- [ ] **Project** (2 h): P3 M4: error-analysis section in README with images and numbers
- [ ] **GenAI** (2 h): Lab: agent mode in GuideBot behind a flag; 10 test questions with expected tool calls

#### Sun 25 Apr
- [ ] **Computer vision** (2 h): Lab: track vehicles in a dashcam video; count line crossings; save the output video
- [ ] **Interview & career** (2 h): Weekly test 18 + mock; plan Week 19

**Week 18 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 19 · Mon 26 Apr – Sun 2 May · Detection API and pre-labelling; MCP

> [!todo] Assignment: `POST /detect` API + Gradio + pre-label export; LabelLens MCP server
> **Deliverable:** `drivesight` API; `labellens` MCP server
> **Done when:** Pre-label output is valid COCO JSON; MCP Inspector lists and runs `validate_annotations`

**Friday questions:** MCP · MCP vs RAG · Camera vs LiDAR · Model-assisted labelling · Serving a model with an API  
**Coding focus:** Spaced repetition

#### Mon 26 Apr
- [ ] **Computer vision** (1 h): Model-assisted pre-labelling: export predictions as COCO JSON for human review
- [ ] **GenAI** (1 h): KodeKloud Crash Course: MCP for Beginners (first half): hosts, clients, servers, tools

#### Tue 27 Apr
- [ ] **Computer vision** (1 h): FastAPI for images: upload, run the model, return JSON boxes; measure latency
- [ ] **Project** (1 h): P3 M5: POST /detect endpoint + Gradio demo

#### Wed 28 Apr
- [ ] **DSA** (1 h): Mixed: 2 medium problems, timed
- [ ] **Project** (1 h): P3 M5: 'drivesight prelabel' command (folder of images to COCO JSON)

#### Thu 29 Apr
- [ ] **Computer vision** (1 h): LiDAR basics: point clouds, the KITTI format, Open3D viewer (read and explore)
- [ ] **GenAI** (1 h): Official MCP 'Build a server' tutorial (Python); run the example

#### Fri 30 Apr
- [ ] **DSA** (1 h): Redo 4 old problems (spaced repetition)
- [ ] **Interview & career** (1 h): Speak agent and MCP answers; apply to 5 AI + 3 CV roles

#### Sat 1 May
- [ ] **Project** (2 h): P3 M5: Dockerfile + tests for /detect; CI
- [ ] **GenAI** (2 h): Mini-project 4: LabelLens MCP server exposing `validate_annotations`; test with MCP Inspector

#### Sun 2 May
- [ ] **Computer vision** (2 h): Stretch lab: show one KITTI LiDAR frame in Open3D; project points onto the camera image
- [ ] **Interview & career** (2 h): Weekly test 19 + mock; plan Week 20

**Week 19 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 20 · Mon 3 May – Sun 9 May · Agent evaluation; Project 3 v1.0

> [!todo] Assignment: P3 v1.0; agent connected to the MCP server; agent evaluation
> **Deliverable:** `drivesight` v1.0; MCP demo
> **Done when:** README with metrics, error analysis and demo GIF; one logged agent run from question to answer

**Friday questions:** Evaluating an agent · Explain Project 3 (3 min) · Perception regression test · Edge cases in driving data · A time you learned something fast  
**Coding focus:** Mixed; SQL review

#### Mon 3 May
- [ ] **Computer vision** (1 h): Edge cases: list hard scenario types from your labelling work (general terms only)
- [ ] **GenAI** (1 h): Agent evaluation: tool-call correctness, task success, steps, cost and latency

#### Tue 4 May
- [ ] **Computer vision** (1 h): Perception validation idea: metrics by object size; regression tests for models
- [ ] **Project** (1 h): P3 M6: mAP by object size (small, medium, large)

#### Wed 5 May
- [ ] **DSA** (1 h): Mixed: 2 medium problems, timed
- [ ] **Project** (1 h): P3 M6: README: metrics table, error analysis, demo GIF, limits

#### Thu 6 May
- [ ] **Computer vision** (1 h): Write answers to 10 CV interview questions
- [ ] **GenAI** (1 h): Connect the LabelLens MCP server to an agent; log one full run

#### Fri 7 May
- [ ] **SQL** (1 h): Review set: 3 problems
- [ ] **Interview & career** (1 h): Practise the 3-minute Project 3 story; apply to 5 AI + 5 CV roles

#### Sat 8 May
- [ ] **Project** (2 h): P3 M6: final training run if needed; tag v1.0
- [ ] **GenAI** (2 h): Mini-project 4 README + 1-minute demo video

#### Sun 9 May
- [ ] **Revision** (2 h): Revision: computer vision and agents (Month 5)
- [ ] **Interview & career** (2 h): Month 5 assessment + full mock 4 (CV, agents, Project 3)

**Week 20 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

> [!success] Month 5 gate (Sun 9 May)
> P3 tagged v1.0; mock 4 ≥ 16/20; applying to CV and perception roles; 91+ applications

## Month 6 · Weeks 21–24 · 10 May 2027 – 6 Jun 2027: Polish, AI system design, interview intensive

**Goal:** portfolio polished, three system designs you can explain, two mock interviews a week, applications at full pace.

### Week 21 · Mon 10 May – Sun 16 May · AI system design 1; portfolio polish

> [!todo] Assignment: RAG system design write-up; GitHub profile; take-home simulation 1
> **Deliverable:** `designs/rag.md`; profile README
> **Done when:** The design fits on 1 page with a diagram; the take-home is finished in 2 hours with tests

**Friday questions:** Design a RAG system · Design an evaluation pipeline · Walk me through your GitHub · Salary expectation · Your questions for the interviewer  
**Coding focus:** Online-test simulation

#### Mon 10 May
- [ ] **AI system design** (1 h): Design a RAG system: parts, chunking, retrieval, caching, evaluation, monitoring, cost
- [ ] **Project** (1 h): P3: final fixes; tag v1.0 if not done

#### Tue 11 May
- [ ] **Revision** (1 h): Revision: ML, 20 questions spoken aloud (Section 10 bank)
- [ ] **DSA** (1 h): 2 medium problems, timed (arrays and hashing)

#### Wed 12 May
- [ ] **Interview & career** (1 h): Mock interview (technical, 45 min) with a peer or an AI voice mock
- [ ] **Project** (1 h): GitHub profile README; pin 4 repos; make READMEs consistent

#### Thu 13 May
- [ ] **AI system design** (1 h): Design an LLM evaluation pipeline: golden set, sampling, judge validation, dashboard
- [ ] **SQL** (1 h): 3 problems, timed (30 min)

#### Fri 14 May
- [ ] **Revision** (1 h): Revision: GenAI, 20 questions (RAG, evaluation, agents)
- [ ] **Interview & career** (1 h): Resume v3; apply to 10 targeted roles (referrals first)

#### Sat 15 May
- [ ] **Project** (2 h): Online demo for P2 or P3 (free option), or polish demo videos; architecture diagrams
- [ ] **DSA** (2 h): Online-test simulation 1: 3 coding problems in 90 min, then review

#### Sun 16 May
- [ ] **Revision** (2 h): Take-home simulation 1: FastAPI + LLM summarizer with tests, in 2 hours
- [ ] **Interview & career** (2 h): Weekly test 21 + full mock; plan Week 22

**Week 21 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 22 · Mon 17 May – Sun 23 May · AI system design 2; HR rounds

> [!todo] Assignment: Data-engine design; take-home simulation 2; portfolio summary
> **Deliverable:** `designs/data_engine.md`; portfolio PDF
> **Done when:** 1-page PDF links all repos and demos

**Friday questions:** Design a perception data engine · Cutting LLM cost and latency · Notice period and relocation · Why this company? · Hardest problem in your projects  
**Coding focus:** Trees and graphs, timed

#### Mon 17 May
- [ ] **AI system design** (1 h): Design a perception data engine: collect, label, QA, train, evaluate, mine hard cases, relabel
- [ ] **Project** (1 h): Write a short LinkedIn article on the Project 2 evaluation results

#### Tue 18 May
- [ ] **Revision** (1 h): Revision: deep learning and CV, 20 questions
- [ ] **DSA** (1 h): 2 medium problems, timed (trees and graphs)

#### Wed 19 May
- [ ] **Interview & career** (1 h): Mock interview: project deep dive (45 min)
- [ ] **Project** (1 h): Polish Mini-project 4 (MCP): README and tests

#### Thu 20 May
- [ ] **AI system design** (1 h): Reliability and cost: rate limits, retries, caching, fallbacks, model choice, latency
- [ ] **SQL** (1 h): 3 problems, timed

#### Fri 21 May
- [ ] **Revision** (1 h): Revision: Python and SQL, 20 questions
- [ ] **Interview & career** (1 h): HR answers: salary, notice period, relocation, why this company; apply to 10 roles

#### Sat 22 May
- [ ] **Project** (2 h): Final pass on all READMEs; 1-page portfolio summary (PDF) with demo links
- [ ] **DSA** (2 h): Online-test simulation 2

#### Sun 23 May
- [ ] **Revision** (2 h): Take-home simulation 2: RAG over 5 PDFs with an eval script, in 2 hours
- [ ] **Interview & career** (2 h): Weekly test 22 + full mock (HR + technical); plan Week 23

**Week 22 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 23 · Mon 24 May – Sun 30 May · Company-specific preparation; two mocks a week

> [!todo] Assignment: Map 2 real job descriptions to your proof; 3-minute demo scripts
> **Deliverable:** `career/jd_map.md`
> **Done when:** Every job-description line maps to a project, a certificate or a "learning now" note

**Friday questions:** Company-specific questions · Your weakest mock topic · Live project demo · A disagreement you handled · Where will you be in 3 years?  
**Coding focus:** Online-test simulation

#### Mon 24 May
- [ ] **AI system design** (1 h): Practise one design on paper in 30 min, then explain it aloud
- [ ] **Project** (1 h): Add one improvement to P2 or P3 that an interviewer asked about

#### Tue 25 May
- [ ] **Revision** (1 h): Revision: ML, DL and CV definitions and formulas (cheat sheet v1)
- [ ] **DSA** (1 h): 2 medium problems, timed

#### Wed 26 May
- [ ] **Interview & career** (1 h): Mock interview 1 of the week (technical)
- [ ] **Project** (1 h): Write a 3-minute live-demo script for each project

#### Thu 27 May
- [ ] **AI system design** (1 h): Map 2 real job descriptions to your proof; research those 2 companies (products, AI use, interview format)
- [ ] **SQL** (1 h): 3 problems, timed

#### Fri 28 May
- [ ] **Revision** (1 h): Revision: top 40 questions from Section 10
- [ ] **Interview & career** (1 h): Mock interview 2 of the week (HR + behavioral); apply to 10 roles

#### Sat 29 May
- [ ] **Project** (2 h): Final portfolio check: links, demos, screenshots, CI badges
- [ ] **DSA** (2 h): Online-test simulation 3

#### Sun 30 May
- [ ] **Revision** (2 h): Revision: your 20 weakest interview questions from mock feedback, spoken aloud
- [ ] **Interview & career** (2 h): Weekly test 23 + full mock; plan Week 24

**Week 23 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

### Week 24 · Mon 31 May – Sun 6 Jun · Final assessment and your next 90 days

> [!todo] Assignment: Final assessment; next-90-days plan
> **Deliverable:** `ai-learning-log/final`
> **Done when:** Final scores in your tracker; the plan lists 3 advanced topics with dates

**Friday questions:** Final mixed set: the top 40 from the answer bank  
**Coding focus:** Final assessments

#### Mon 31 May
- [ ] **AI system design** (1 h): Review your 3 designs (RAG, eval pipeline, data engine); 1-page cheat sheet
- [ ] **Project** (1 h): Final README review; update the project lines on your resume with final metrics

#### Tue 1 Jun
- [ ] **Revision** (1 h): Revision: ML and DL cheat sheet
- [ ] **DSA** (1 h): 2 problems, timed (mixed)

#### Wed 2 Jun
- [ ] **Interview & career** (1 h): Final mock interview 1 (technical, 60 min)
- [ ] **Project** (1 h): Record final 2-minute demo videos for all projects

#### Thu 3 Jun
- [ ] **AI system design** (1 h): Mock system design (30 min) with feedback
- [ ] **SQL** (1 h): Final SQL test: 4 problems in 40 min

#### Fri 4 Jun
- [ ] **Revision** (1 h): Revision: GenAI and CV
- [ ] **Interview & career** (1 h): Final mock interview 2 (HR); apply to 10 roles; follow up on pending ones

#### Sat 5 Jun
- [ ] **DSA** (2 h): Final coding assessment: 3 problems in 90 min
- [ ] **Revision** (2 h): Retrospective + next-90-days plan (advanced topics list)

#### Sun 6 Jun
- [ ] **Revision** (2 h): Final 6-month written assessment (90 min, all tracks)
- [ ] **Interview & career** (2 h): Final full mock (60 min); set your weekly job-search routine

**Week 24 checklist (Sunday)**
- [ ] 18 hours done (15 in a festival week)
- [ ] All 14 blocks done or moved to a named slot
- [ ] Assignment passes its "Done when" check
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test ≥ 70%: ___%
- [ ] Mock done, score ___/20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned: ___
- [ ] Learning log updated; next week planned

> [!success] Month 6 gate (Sun 6 Jun)
> Final mocks ≥ 16/20; final written test ≥ 75%; 131+ applications; a weekly job-search routine in place

## Catch-up rules

1. **Missed one weekday:** don't double the next day. Move only that day's project or interview block to the next free slot; drop a revision or DSA block instead.
2. **Missed 2+ days:** drop stretch items first (KITTI LiDAR lab, tracking video, GuideBot agent mode, LinkedIn article). Never drop a project milestone or the Sunday mock.
3. **A whole week behind:** shift by one week and shorten Month 6 polish (Weeks 22–23 have room). Never skip a month-end assessment.
4. **Ahead of plan:** add depth to the current project, not new topics.

**Tamil note:** Daily konjam konjam pannuna podhum. Consistency dhaan mukkiyam.
