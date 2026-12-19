# Personalized 6-month technical AI career roadmap

Dec 12, 2026 · @Gautam

By **Sunday 30 May 2027** you will be ready for **junior GenAI / AI evaluation engineer roles**, with **computer vision and perception-data roles** as a second track. You start applying for bridge roles in Week 3, not after six months.

| Plan item | Detail |
| --- | --- |
| Time | 24 weeks × 18 hours = 432 hours; weekdays 2 × 1 h, weekends 2 × 2 h; never more than two topics a day |
| Projects | P1 LabelLens (Week 7), P2 GuideBot (Week 14), P3 DriveSight (Week 20), plus two small projects |
| Certificates | HackerRank Python (Basic) and SQL (Basic) in Week 4, SQL (Intermediate) in Week 8, Problem Solving (Basic) in Week 12 |
| Applications | Bridge roles from Week 3; AI evaluation from Week 11; junior AI engineer from Week 12; CV and perception from Week 18 |
| Interview practice | Every week from Week 1: Friday speaking practice, Sunday test and mock interview |

**How to use this doc:** read Sections 1–4 once. Every Sunday, open Section 6 for the coming week, Section 8 for its assignment and Section 10 for its questions, then tick the checklist in Section 13.

**Tamil note:** Daily konjam konjam pannuna podhum. Consistency dhaan mukkiyam.

## 1. Career Assessment

Your most realistic target is a **junior GenAI / LLM application engineer with an evaluation focus**. Your strong second path is **perception (computer vision) data work** for autonomous driving. Start applying for bridge roles in Week 3 and for junior AI engineer roles from Week 12.

### What you already bring

- **LLM evaluation experience (Innodata, Meta project):** you know how to judge AI answers for accuracy, relevance and guideline compliance. Most freshers have never done this.
- **Autonomous-driving perception data (Randstad, NVIDIA project):** video, object labelling, traffic signs, traffic lights, obstacles and LiDAR-related data. You know how perception datasets are built and where they go wrong.
- **A quality mindset:** following detailed guidelines, spotting errors and inconsistencies, staying consistent across thousands of items.
- **ECE fundamentals:** signals and systems, convolution, filtering and sensors. These connect directly to CNNs and to camera and LiDAR data.
- **A coding base:** intermediate Python and SQL, basic FastAPI, and a start with LangChain.

### What is missing today

- **Proof that you can build software.** You have no professional coding yet, so GitHub projects must show it. If your employer allows it, small automation at work helps even more.
- **ML and deep learning fundamentals.** Interviewers ask about them even for GenAI roles.
- **Python fluency.** You know Python, but after a gap you need practice, not a new beginner course.
- **Spoken English confidence.** It improves with weekly speaking practice, which this plan schedules from Week 1.

### The market, simply

Annotation experience alone rarely turns into an engineering job. It turns into one when you add code that automates, measures or improves AI work.

Entry-level "AI engineer" roles are crowded, so your edge is a niche: *I know how AI quality is measured, and I can build that in code.* Fully remote roles for freshers are fewer than hybrid ones. AI-training platforms are remote; hybrid roles in Chennai and Bangalore are realistic.

### Recommended directions, ranked

| Rank | Direction | Job titles to search | Why it fits you | Start applying |
| --- | --- | --- | --- | --- |
| 1 | GenAI / LLM application engineer (evaluation focus) | Junior AI Engineer, GenAI Developer, LLM Application Developer, Python Developer (AI) | Builds on Innodata evaluation, Python, FastAPI and LangChain; strong long-term growth | Week 12 |
| 2 | AI evaluation / AI QA engineer | AI Evaluation Engineer, GenAI QA Engineer, LLM Evaluation Engineer | Closest to your experience: you automate what you did by hand | Week 11 |
| 3 | Perception / computer vision data engineer | Perception Data Engineer, ML Data Engineer, ADAS Data or Validation Engineer, Junior CV Engineer | Builds on NVIDIA AV work and your ECE degree; automotive tech centres exist in Chennai, Bangalore, Pune and Hyderabad | Week 18 |
| Bridge | Technical AI trainer / technical LLM evaluator | AI Trainer (Python or Coding), LLM Evaluation Specialist, AI Data Quality Analyst | Uses your current skills plus Python; mostly remote; a step up from pure annotation | Week 3 |

**Long-term options** (1–3 years after your first technical role): ML engineer, MLOps engineer, AI agents engineer, computer vision engineer, applied scientist (usually needs an MS).

**Not recommended now:** data scientist (statistics-heavy and crowded), research roles (need MS/PhD), pure MLOps (needs infrastructure experience), standalone prompt engineer (few real openings).

### Entry-level readiness vs advanced expertise

| Area | Entry-level ready by Week 24 | Advanced (after your first job) |
| --- | --- | --- |
| Programming | Python fluency, easy–medium DSA, pytest | Large codebases, software design patterns |
| Data | SQL with window functions, pandas | Spark, Airflow, data warehouses |
| Machine learning | scikit-learn workflow, metrics, model choice | Advanced statistics, research-level ML |
| Deep learning | PyTorch basics, CNNs, transfer learning | Training large models, distributed training, CUDA |
| GenAI | Prompting, RAG, evaluation, basic agents and MCP | LLM fine-tuning at scale, model serving and optimization |
| Computer vision | YOLO fine-tuning, IoU and mAP, error analysis, tracking basics | 3D detection, bird's-eye-view models, sensor fusion |
| Engineering | FastAPI, Docker, Git, GitHub Actions CI | Kubernetes, cloud architecture, MLOps platforms |
| Career | 3 portfolio projects you can explain clearly | Production experience, leading projects |

**Tamil note:** Unga annotation experience-a "repetitive work"-nu ninaikadheenga. Adhu dhaan unga advantage — adha code-oda serthu kaatanum.

## 2. Current Skill Gap Analysis

You need to **revise 5 skills**, **learn 7 from scratch**, and you can **postpone 7 areas**. None of your existing skills needs a full beginner course: you revise them by doing timed practice and real project work.

| Skill | Your level now | Entry-level target by Week 24 | Action | When |
| --- | --- | --- | --- | --- |
| Python | Intermediate, rusty after a gap | Clean functions, classes, generators, decorators, tests; easy–medium problems in 20–30 min | **Revise** with a diagnostic test, then daily practice | Weeks 1–4 heavy, then weekly DSA |
| SQL | Intermediate (joins, subqueries) | CTEs, CASE, window functions; 2 medium problems in 30 min | **Revise** + interview practice | Weeks 1–8, then 1 hour a week |
| FastAPI | Basic routing and endpoints | Pydantic models, file upload, error handling, tests, Docker | **Revise** by using it in all 3 projects | Weeks 4, 7, 11–14, 19 |
| Git | Basic | Branches, pull requests, clear commits, fixing merge conflicts | **Revise**, then use daily | Weeks 1–2, then daily |
| Linux | Basic | Terminal, permissions, processes, environment variables, ssh | **Revise** | Week 1, then daily use |
| Machine learning | Not studied | Explain and implement regression, classification, trees, ensembles, validation and metrics with scikit-learn | **Learn from scratch** (practical level) | Weeks 5–12 |
| Deep learning | Not studied | PyTorch training loop, CNNs, transfer learning, the idea of transformers | **Learn from scratch** | Weeks 13–16 |
| GenAI / LLM apps | Fundamentals, LangChain experiments | LLM APIs, prompting, structured output, RAG, evaluation, basic agents and MCP | **Learn properly**, in order | Weeks 1–12, 17–24 |
| LLM evaluation (technical) | Strong human-evaluation experience | Golden datasets, retrieval metrics, LLM-as-judge, judge–human agreement, automated tests | **Learn the code side** of what you already do | Weeks 8–11 |
| Computer vision | Domain exposure (labelling) | OpenCV basics, annotation formats, YOLO fine-tuning, IoU and mAP, error analysis, tracking basics | **Learn implementation** | Weeks 2–7 (formats), 15–21 |
| Data handling | Not listed | NumPy, pandas, matplotlib for cleaning, grouping and plotting | **Learn** (short) | Weeks 5–7 |
| Docker and CI | Not listed | Dockerfile, docker compose, GitHub Actions that run tests | **Learn** | Weeks 12–14 |
| Math and statistics | ECE background | Vectors, dot product, probability, mean and variance, gradient idea | **Refresh only inside ML lessons** | Weeks 5–12 |
| Spoken technical English | Limited confidence | Explain any project calmly in 2 minutes | **Practise weekly** | Weeks 1–24 |

### Postpone until after your first technical job

- Kubernetes, cloud certifications (AWS/Azure), Terraform
- Spark, Airflow and big-data tools
- MLOps platforms (Kubeflow, SageMaker, full MLflow setups)
- Fine-tuning large LLMs, model serving and GPU optimization (vLLM, CUDA)
- 3D object detection, bird's-eye-view models, sensor fusion
- Reinforcement learning, diffusion models and GANs
- Deep math (proofs, calculus derivations) and research papers in depth

### Skip for now (choose one tool, not many)

- TensorFlow and Keras: learn **PyTorch** only.
- LlamaIndex, CrewAI, AutoGen: learn **LangChain + LangGraph** only.
- Several vector databases: learn **Chroma** only (the ideas transfer).
- Streamlit: use **Gradio** only for demos.

**Tamil note:** Theriyadha ellathayum ippove kathukka vendam. "Postpone" list-la irukkiradha job kidaicha apram paarkalam.

## 3. Independent Subject Selection

The plan uses **13 subjects in four priority tiers**, adding up to your 432 hours (24 weeks × 18 hours). Tier 1 and Tier 2 make you employable. Tier 3 makes you stand out. Tier 4 waits until after your first technical job.

| Priority | Subject | Why you need it | Depth by Week 24 | Dedicated hours |
| --- | --- | --- | --- | --- |
| Tier 1: essential | Python + problem solving (DSA) | Every technical interview and online test starts with Python coding | Fluent Python; about 90 easy–medium problems solved | 55 |
| Tier 1: essential | SQL | Asked in most AI and data interviews; you already know it, so it is a quick win | Window functions; LeetCode SQL 50 done; 2 HackerRank certificates | 24 |
| Tier 1: essential | GenAI apps: LLM APIs, prompting, structured output, RAG, evaluation | The most common requirement in entry-level AI engineer posts; evaluation is your differentiator | Build, measure and explain a RAG app end to end | 34 |
| Tier 1: essential | Engineering basics: Git, Linux, FastAPI, pytest, Docker, CI | Shows you can ship working software, not only notebooks | A Dockerized API with tests and CI | 16 (+ inside projects) |
| Tier 1: essential | Portfolio projects (3 main + 1 small) | Proof of skill replaces missing professional coding experience | 3 finished, documented GitHub repos | 95 |
| Tier 1: essential | Interview skills and technical English | Decides interviews as much as knowledge does | Calm 2-minute answers; 24 weekly mocks done | 78 |
| Tier 2: important | Machine learning fundamentals (scikit-learn) | Interviewers test ML basics even for GenAI roles | Explain and implement common models, validation and metrics | 33 |
| Tier 2: important | Data handling: NumPy, pandas, matplotlib | Needed in every ML and evaluation task | Clean, join, group and plot data | 5 (+ used in labs) |
| Tier 2: important | Deep learning with PyTorch | Base for computer vision and for understanding LLMs | Train a CNN; fine-tune a pretrained model | 20 |
| Tier 3: differentiator | Computer vision for driving data: OpenCV, YOLO, IoU/mAP, FiftyOne, tracking | Turns your NVIDIA labelling experience into ML experience | Fine-tune a detector and analyze its errors | 24 |
| Tier 3: differentiator | Agents, tool calling and MCP | Fast-growing requirement in AI engineer posts | A small agent that calls your own tool through MCP | 16 |
| Tier 3: differentiator | AI system design basics | AI engineer interviews ask "How would you design…?" | Explain a RAG system, an evaluation pipeline and a data engine | 8 |
| Support | Revision and month-end assessments | Keeps older topics fresh | Monthly revision blocks + weekly tests | 24 |
| Tier 4: postpone | Kubernetes, cloud certificates, MLOps platforms, LLM fine-tuning at scale, CUDA, 3D perception | Not needed for entry-level roles | — | 0 |

Project blocks also give extra practice in Python, FastAPI, SQL, Docker and pandas, so your real practice time for those skills is higher than the dedicated hours.

### Tool choices (one per job, to avoid confusion)

- **PyTorch, not TensorFlow.** Most current computer vision and GenAI code uses PyTorch. One framework learned well beats two learned badly.
- **LangChain + LangGraph.** They appear in many job posts and you already started. You first build one RAG without any framework (Week 6), so you understand what LangChain does for you. Use the current [LangChain docs](https://docs.langchain.com/oss/python/langchain/rag), because many older tutorials use removed APIs.
- **DeepEval for LLM evaluation.** It runs pytest-style tests with RAG metrics and LLM-as-judge ([RAG quickstart](https://deepeval.com/docs/getting-started-rag)). RAGAS uses the same ideas; know its name for interviews.
- **Gemini API free tier + Ollama.** Both cost nothing. Ollama runs small models on your laptop; the free API gives better quality, within [rate limits](https://ai.google.dev/gemini-api/docs/rate-limits). Never send confidential work data to either.
- **Ultralytics YOLO for detection.** It is the fastest path from labelled data to a working detector. The latest released family is [YOLO26](https://docs.ultralytics.com/models/yolo26/).
- **Chroma for vectors.** The simplest local vector database; the ideas transfer to pgvector, Qdrant and others.
- **One public driving dataset for two projects.** The [Udacity Self Driving Car dataset](https://public.roboflow.com/object-detection/self-driving-car) (re-labelled by Roboflow, MIT licence) lets you show the full story from label QA to a trained model.

**Tamil note:** Oru tool-a nalla kathukonga. Adhe concept matha tool-layum use aagum.

## 4. Learning Sequence

Four things happen every week from Day 1: programming revision or practice, one new AI subject, project work, and interview practice. The new AI subject changes in a fixed order: GenAI basics, ML, LLM evaluation, deep learning, computer vision and agents, then system design.

*Chart: Tracks run in parallel; a project ships every 6 to 7 weeks (This plan · 24 weeks, 12 tracks · week numbers match Sections 5 and 6)*

Each project uses what the weeks before it taught. Applications start in three waves as your proof grows: Week 3, Week 11 and Week 18.

### Why this order

1. **GenAI first (Weeks 1–4).** You already know LLM evaluation, so LLM API work gives quick wins while Python and SQL come back.
2. **Project 1 before ML (Weeks 2–7).** LabelLens needs only Python, SQL and FastAPI. It revises them through real work and uses your NVIDIA domain knowledge.
3. **ML before deep learning (Weeks 5–12).** Loss, gradient descent, overfitting and metrics are the same ideas in deep learning, and they are faster to learn on small tables of data.
4. **RAG before evaluation (Weeks 5–11).** You need a working system before you can measure it. Measuring it then becomes Project 2's strength.
5. **Deep learning before detection (Weeks 13–16, then 15–21).** YOLO training makes sense only after training loops, CNNs and transfer learning.
6. **Agents and MCP late (Weeks 17–20).** Agents wrap tools around RAG and APIs, so they build on everything before.
7. **System design last (Weeks 21–24).** You design systems from parts you have already built.

### How every week is shared

| Time slot | What goes there |
| --- | --- |
| Weekdays, Block 1 (1 h) | The month's main subject (Python and SQL, then ML, deep learning, computer vision, system design), or DSA/SQL practice |
| Weekdays, Block 2 (1 h) | A second subject: GenAI, project work or engineering tools |
| Friday, Block 2 (1 h) | Interview speaking practice + job applications (from Week 3) |
| Saturday (2 h + 2 h) | Project deep work + a lab, certificate test or online-test simulation |
| Sunday (2 h + 2 h) | A lab, assignment, project step or revision + the weekly test and mock interview |

Two habits make revision automatic without adding topics:

- **First 10 minutes of every block:** re-read your notes from the last session on that subject.
- **Last 5 minutes:** write 3 lines in your learning log: what you did, what confused you, what is next.

**Tamil note:** Ellam onna padikka vendam. Daily rendu topic, weekly oru project step: idhu dhaan rhythm.

## 5. Complete 6-Month Roadmap

The plan runs **24 weeks, from Monday 14 December 2026 to Sunday 30 May 2027**, in six 4-week months. Every month ends with an assessment and a full mock interview; Section 12 lists what you must be able to do at each month-end.

Festival weeks: Christmas (Week 2), New Year (Week 3), Pongal (Week 5), Republic Day (Week 7) and Tamil New Year (Week 18). If you lose a day, use the catch-up rule in Section 13 instead of doubling the next day.

### Month 1 · Weeks 1–4 · 14 Dec to 10 Jan: Restart and foundations

**Goal:** Python and SQL back to interview level, first LLM programs, Project 1 started, bridge-role applications started.

| Week | Dates        | New learning                                 | Practice and revision                                 | Project                          | Interview and career                        |
| ---- | ------------ | -------------------------------------------- | ----------------------------------------------------- | -------------------------------- | ------------------------------------------- |
| 1    | 14–20 Dec    | How LLMs work; first Gemini and Ollama calls | Python and SQL diagnostic; Git and Linux setup        | Assignment: LLM response rater   | "Tell me about yourself" v1; Innodata story |
| 2    | 21–27 Dec    | Prompting; structured output                 | Files, OOP; joins and aggregates                      | P1 M1: `stats` command           | NVIDIA story                                |
| 3    | 28 Dec–3 Jan | LangChain basics; local models               | Generators, decorators, pytest; CTEs                  | P1 M2: validation rules          | Resume v1; first 3 applications             |
| 4    | 4–10 Jan     | Tokens, streaming, retries; FastAPI revision | Window functions; Python and SQL (Basic) certificates | P1 M3: format conversion + tests | Month 1 assessment and mock                 |

### Month 2 · Weeks 5–8 · 11 Jan to 7 Feb: Data, ML start, RAG; Project 1 ships

**Goal:** ML basics and RAG understood and coded; Project 1 v1.0 on GitHub.

| Week | Dates | New learning | Practice and revision | Project | Interview and career |
| --- | --- | --- | --- | --- | --- |
| 5 | 11–17 Jan | Linear regression; embeddings; Chroma | NumPy; pandas 1–3; stack problems | P1 M4: annotator agreement | ML-basics answers |
| 6 | 18–24 Jan | Logistic regression and metrics; RAG from scratch | pandas 4–6; stack problems | P1 M5: SQLite reports | Metrics answers |
| 7 | 25–31 Jan | Feature preparation and overfitting; LangChain RAG | matplotlib; binary search | P1 M6: API, README, **v1.0** | Project 1 story |
| 8 | 1–7 Feb | scikit-learn pipelines; evaluation methods; LLM-as-judge | SQL (Intermediate) certificate; async Python | P2 M1: ingestion pipeline | Month 2 assessment and full mock |

### Month 3 · Weeks 9–12 · 8 Feb to 7 Mar: ML core and LLM evaluation; Project 2 MVP

**Goal:** classical ML complete; Project 2 built and measured; applications to AI evaluation and junior AI engineer roles started.

| Week | Dates | New learning | Practice and revision | Project | Interview and career |
| --- | --- | --- | --- | --- | --- |
| 9 | 8–14 Feb | Decision trees, random forests, XGBoost; DeepEval | Tree problems | P2 M2–M3: cited answers, golden set | Ensemble answers |
| 10 | 15–21 Feb | K-means, PCA, bias-variance, L1/L2; judge validation | Tree BFS; class-imbalance lab | P2 M4: DeepEval + human ratings | "Design a document Q&A bot" |
| 11 | 22–28 Feb | Feature importance; guardrails | Heap problems | P2 M5: API, UI, tests; ML mini-project done | **Start AI-evaluation applications** |
| 12 | 1–7 Mar | Neural network basics; Docker | Problem Solving (Basic) certificate | P2 in Docker Compose | Resume v2; **start junior AI engineer applications**; Month 3 mock |

### Month 4 · Weeks 13–16 · 8 Mar to 4 Apr: Deep learning and engineering; Project 2 v1.0; Project 3 starts

**Goal:** PyTorch training loop and CNNs understood; Project 2 released with CI; first detector trained.

| Week | Dates | New learning | Practice and revision | Project | Interview and career |
| --- | --- | --- | --- | --- | --- |
| 13 | 8–14 Mar | PyTorch basics; GitHub Actions CI | Linked-list problems | P2: CI, request logging, demo | PyTorch and Docker answers |
| 14 | 15–21 Mar | Neural network classification; first CNN | Mixed DSA | P2 **v1.0** + LinkedIn post | Project 2 deep dive |
| 15 | 22–28 Mar | Convolution, transfer learning; OpenCV | Graph BFS problems | P3 M1: dataset + label QA with LabelLens | CNN answers |
| 16 | 29 Mar–4 Apr | Attention idea; IoU, NMS, mAP | Mixed DSA | P3 M2: baseline + first fine-tune | Month 4 assessment and mock |

### Month 5 · Weeks 17–20 · 5 Apr to 2 May: Computer vision and agents; Project 3 ships

**Goal:** a detector trained, analyzed and served; a small agent that uses your tools through MCP; CV-role applications started.

| Week | Dates | New learning | Practice and revision | Project | Interview and career |
| --- | --- | --- | --- | --- | --- |
| 17 | 5–11 Apr | Augmentation, validation metrics; tool calling | Interval problems | P3 M3: experiments, ONNX speed | Detection answers |
| 18 | 12–18 Apr | FiftyOne evaluation and label mistakes; tracking; LangGraph | Backtracking (light) | P3 M4: label fixes + retrain | **Start CV and perception applications** |
| 19 | 19–25 Apr | Pre-labelling; LiDAR basics; MCP | Spaced repetition of old problems | P3 M5: `/detect` + Gradio; MCP server | Agent and MCP answers |
| 20 | 26 Apr–2 May | Agent evaluation; perception validation | Mixed DSA | P3 M6: **v1.0** | Month 5 assessment and mock |

### Month 6 · Weeks 21–24 · 3 May to 30 May: Polish, system design, interview intensive

**Goal:** portfolio polished, three system designs you can explain, two mock interviews a week, applications at full pace.

| Week | Dates | New learning | Practice and revision | Project | Interview and career |
| --- | --- | --- | --- | --- | --- |
| 21 | 3–9 May | Designing a RAG system and an evaluation pipeline | ML and GenAI revision; online-test simulation | GitHub profile and demos | Resume v3; 10 applications |
| 22 | 10–16 May | Designing a data engine; reliability and cost | DL, CV, Python and SQL revision | READMEs; 1-page portfolio summary | HR answers; full mock |
| 23 | 17–23 May | Mapping job descriptions to your proof | Weak areas; top 40 questions | Live-demo scripts | Two mocks; 10 applications |
| 24 | 24–30 May | — | Final coding, SQL and written tests | Final README review | Final mocks; next-90-days plan |

## 6. Exact Daily Timetable

Every week has the same shape: **2 hours on weekdays (two 1-hour blocks)** and **4 hours on Saturday and Sunday (two 2-hour blocks)**, 18 hours in total. Each day has exactly two topics. All 168 days were checked: every week adds up to 18 hours, and no day has a third topic.

- **Clock times:** pick one start time that fits your shift and keep it every day (for example, weekdays 8–10 pm; weekends 9–11 am and 5–7 pm). Take a 5-minute break between weekday blocks and a 10-minute break inside each 2-hour block.
- **Inside every block:** the first 10 minutes revise your notes from the last session on that subject; the last 5 minutes go to 3 lines in your learning log.
- **Codes:** P1, P2 and P3 are the portfolio projects in Section 9; M1, M2… are their milestones. Resource names refer to Section 7.

### Month 1 (Weeks 1–4, 14 Dec 2026 to 10 Jan 2027): Restart and foundations

#### Week 1: 14 Dec to 20 Dec 2026 · Restart: diagnose Python and SQL, first LLM calls

| Day        | Block 1                                                                                                                                | Block 2                                                                                                                    |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Mon 14 Dec | **Python** (1 h): Diagnostic: solve 4 easy HackerRank Python problems in 45 min; list your weak areas                                  | **GenAI** (1 h): Karpathy 'Deep Dive into LLMs', first 60 min (data, tokens); write 10 simple notes                        |
| Tue 15 Dec | **SQL** (1 h): Install PostgreSQL; LeetCode SQL 50 'Select' section (5 problems)                                                       | **GenAI** (1 h): Karpathy Deep Dive, next 60 min (training, inference, base vs assistant model)                            |
| Wed 16 Dec | **Python** (1 h): Revise strings, lists, dicts, sets, comprehensions: 8 small exercises from your weak areas                           | **Git & Linux** (1 h): KodeKloud GIT for Beginners: intro, init, add, commit, log (with labs)                              |
| Thu 17 Dec | **SQL** (1 h): SQL 50 'Basic Joins': first 4 problems                                                                                  | **GenAI** (1 h): Get a Gemini API key and install Ollama; first Python call to each                                        |
| Fri 18 Dec | **DSA** (1 h): NeetCode Arrays & Hashing: Contains Duplicate, Valid Anagram, Two Sum                                                   | **Interview & career** (1 h): Write 'Tell me about yourself' v1 (8 sentences); record 3 takes on your phone                |
| Sat 19 Dec | **Git & Linux** (2 h): KodeKloud Crash Course: Linux for Absolute Beginners; set up VS Code, venv, Git config, SSH key, GitHub profile | **Python** (2 h): Functions, `*args`/`**kwargs`, lambda, sorting with key; script that reads a JSON file and prints counts |
| Sun 20 Dec | **GenAI** (2 h): Assignment 1: LLM response rater v0 (10 prompts, 2 models, your rubric ratings in CSV)                                | **Interview & career** (2 h): Weekly test 1 + mock: self-intro and Innodata story; plan Week 2                             |

#### Week 2: 21 Dec to 27 Dec 2026 · Files, OOP and prompting; Project 1 starts

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 21 Dec | **Python** (1 h): Files (CSV/JSON), exceptions, `with`; load a COCO annotation file and count images and boxes | **GenAI** (1 h): Prompting basics: system instructions, few-shot examples, output format (Gemini prompting guide) |
| Tue 22 Dec | **SQL** (1 h): SQL 50 'Basic Joins': remaining problems | **GenAI** (1 h): Structured output: JSON checked by a Pydantic model (Gemini structured output docs) |
| Wed 23 Dec | **Python** (1 h): OOP: classes, `__init__`, methods, `@dataclass`; write a BoundingBox class with area() and iou() | **Project** (1 h): P1 setup: repo 'labellens', folders, README skeleton, requirements; download the dataset export |
| Thu 24 Dec | **SQL** (1 h): SQL 50 'Basic Aggregate Functions': 4 problems | **GenAI** (1 h): Mini eval: zero-shot vs few-shot on 10 test cases; record accuracy in a table |
| Fri 25 Dec | **DSA** (1 h): Arrays & Hashing: Group Anagrams, Top K Frequent Elements | **Interview & career** (1 h): Write and record your Innodata and NVIDIA explanation scripts |
| Sat 26 Dec | **Project** (2 h): P1 M1: parse COCO JSON into dataclasses; 'stats' command (images, boxes, boxes per class) | **Git & Linux** (2 h): KodeKloud Git: branches, merge, remotes, push; feature branch + pull request on P1 |
| Sun 27 Dec | **Project** (2 h): P1 M1: YOLO txt parser + box-size histogram (matplotlib); clean commits | **Interview & career** (2 h): Weekly test 2 + mock: self-intro + both experience stories; plan Week 3 |

#### Week 3: 28 Dec to 3 Jan 2027 · Python depth, LangChain basics, first applications

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 28 Dec | **Python** (1 h): Iterators, generators (`yield`), decorators; write a `@timer` decorator | **GenAI** (1 h): LangChain quickstart: chat models, messages, prompt templates |
| Tue 29 Dec | **SQL** (1 h): CTEs and CASE WHEN; SQL 50 'Sorting and Grouping': 3 problems | **GenAI** (1 h): LangChain structured output; rebuild your rubric grader with LangChain |
| Wed 30 Dec | **Python** (1 h): Type hints, context managers; pytest basics: 5 tests for BoundingBox | **Project** (1 h): P1 M2: rules part 1: box outside image, zero area, tiny box |
| Thu 31 Dec | **SQL** (1 h): SQL 50 'Advanced Select and Joins': 3 problems | **GenAI** (1 h): Same chain with a local Ollama model; compare speed and quality in 5 lines |
| Fri 1 Jan | **DSA** (1 h): Two Pointers: Valid Palindrome, Two Sum II, 3Sum | **Interview & career** (1 h): Speak answers to 5 LLM-basics questions; apply to 3 bridge roles |
| Sat 2 Jan | **Project** (2 h): P1 M2: rules part 2: duplicate boxes (IoU > 0.9), unknown class, image with no labels; issues CSV | **Interview & career** (2 h): Resume v1 + LinkedIn headline and About; shortlist 10 bridge roles |
| Sun 3 Jan | **Python** (2 h): Mixed practice: 10 HackerRank Python problems (certificate preparation) | **Interview & career** (2 h): Weekly test 3 + mock; plan Week 4 |

#### Week 4: 4 Jan to 10 Jan 2027 · Window functions, FastAPI revision, first certificates

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 4 Jan | **Python** (1 h): collections (Counter, defaultdict, deque) and the logging module | **GenAI** (1 h): Tokens, context window, temperature, streaming, retries and timeouts; handle a rate-limit error |
| Tue 5 Jan | **SQL** (1 h): Window functions 1: ROW\_NUMBER, RANK, DENSE\_RANK (PostgreSQL tutorial + techTFQ video) | **FastAPI** (1 h): FastAPI revision: first steps, path and query parameters, request body with Pydantic |
| Wed 6 Jan | **SQL** (1 h): Window functions 2: LAG, LEAD, running totals; 3 practice problems | **Project** (1 h): P1 M3: IoU utility + COCO to YOLO conversion (and back) |
| Thu 7 Jan | **FastAPI** (1 h): FastAPI: response models, error handling, tests with TestClient | **GenAI** (1 h): Assignment: POST /rate endpoint that calls your LLM grader and returns JSON |
| Fri 8 Jan | **DSA** (1 h): Sliding Window: Best Time to Buy and Sell Stock, Longest Substring Without Repeating Characters | **Interview & career** (1 h): Speak 5 Python interview answers; apply to 3 roles |
| Sat 9 Jan | **Python** (2 h): Take the HackerRank Python (Basic) certificate test (90 min); review mistakes | **Project** (2 h): P1 M3: pytest suite (15+ tests), package structure, CLI with argparse |
| Sun 10 Jan | **SQL** (2 h): Take the HackerRank SQL (Basic) certificate; then SQL 50 ranking problems | **Interview & career** (2 h): Month 1 assessment + 30-min technical mock + Month 1 review |

### Month 2 (Weeks 5–8, 11 Jan to 7 Feb 2027): Data, ML start, RAG; Project 1 ships

#### Week 5: 11 Jan to 17 Jan 2027 · NumPy and pandas, ML start, embeddings (Pongal week)

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 11 Jan | **Machine learning** (1 h): MLCC Linear regression: model, loss, gradient descent (lessons + interactive) | **GenAI** (1 h): Embeddings and cosine similarity; sentence-transformers quickstart: embed 20 sentences |
| Tue 12 Jan | **Data (NumPy/pandas)** (1 h): NumPy basics: arrays, shapes, broadcasting, vectorization | **GenAI** (1 h): Semantic search: top-3 retrieval over 50 guideline-style sentences |
| Wed 13 Jan | **DSA** (1 h): Stack: Valid Parentheses, Min Stack | **Project** (1 h): P1 M4: script that creates 'annotator B' labels (jitter, drop, wrong class) |
| Thu 14 Jan | **Machine learning** (1 h): MLCC Linear regression: learning rate, batch size, epochs + programming exercise | **GenAI** (1 h): Chroma: persistent collection, add documents with metadata, query |
| Fri 15 Jan | **SQL** (1 h): 2 window-function problems + design tables for annotation tasks | **Interview & career** (1 h): Speak 5 ML-basics answers; apply to 3 roles |
| Sat 16 Jan | **Project** (2 h): P1 M4: match boxes by IoU; precision, recall and F1 of annotator B vs A; class agreement | **Data (NumPy/pandas)** (2 h): Kaggle Pandas course lessons 1–3; load the P1 issues CSV into pandas |
| Sun 17 Jan | **Machine learning** (2 h): Lab: linear regression with scikit-learn (California housing); MAE and MSE; plot predictions | **Interview & career** (2 h): Weekly test 5 + mock; plan Week 6 |

#### Week 6: 18 Jan to 24 Jan 2027 · Classification metrics; RAG from scratch

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 18 Jan | **Machine learning** (1 h): MLCC Logistic regression: sigmoid, log loss | **GenAI** (1 h): Chunking: fixed size vs paragraph vs recursive; pros and cons |
| Tue 19 Jan | **Data (NumPy/pandas)** (1 h): Kaggle Pandas lessons 4–6: grouping, data types, renaming and combining | **GenAI** (1 h): RAG from scratch part 1: load 5 docs, chunk, embed, store in Chroma |
| Wed 20 Jan | **DSA** (1 h): Stack: Evaluate Reverse Polish Notation, Daily Temperatures | **Project** (1 h): P1 M4: Cohen's kappa for class labels; agreement summary |
| Thu 21 Jan | **Machine learning** (1 h): MLCC Classification: threshold, confusion matrix, precision, recall, F1, ROC and AUC | **GenAI** (1 h): RAG from scratch part 2: retrieve top-k, prompt with context, answer with sources |
| Fri 22 Jan | **SQL** (1 h): 2 medium problems (joins + window functions) | **Interview & career** (1 h): Speak metric answers (precision vs recall with a pedestrian example); apply to 3 roles |
| Sat 23 Jan | **Project** (2 h): P1 M5: store issues and agreement results in SQLite; write 5 SQL report queries | **Machine learning** (2 h): Lab: logistic regression classifier + confusion matrix + classification report |
| Sun 24 Jan | **GenAI** (2 h): Assignment: improve your RAG: citations, 'I don't know' answers, test 10 questions | **Interview & career** (2 h): Weekly test 6 + mock; plan Week 7 |

#### Week 7: 25 Jan to 31 Jan 2027 · Data preparation and overfitting; LangChain RAG; Project 1 v1.0

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 25 Jan | **Machine learning** (1 h): MLCC Working with numerical data + categorical data (scaling, one-hot encoding) | **GenAI** (1 h): LangChain RAG tutorial: loaders, text splitters, vector store retriever |
| Tue 26 Jan | **Data (NumPy/pandas)** (1 h): matplotlib for reports: bar, histogram, scatter; save figures | **FastAPI** (1 h): FastAPI file upload (UploadFile) for P1 |
| Wed 27 Jan | **DSA** (1 h): Binary Search: Binary Search, Search a 2D Matrix | **Project** (1 h): P1 M6: FastAPI endpoints POST /validate and GET /health |
| Thu 28 Jan | **Machine learning** (1 h): MLCC Datasets, generalization and overfitting: splits, overfitting, regularization idea | **GenAI** (1 h): LangChain RAG: metadata filters, return sources; compare with your own version |
| Fri 29 Jan | **SQL** (1 h): 2 interview-style problems + what an index is and why it helps | **Interview & career** (1 h): Practise the 2-minute Project 1 story; apply to 3 roles |
| Sat 30 Jan | **Project** (2 h): P1 M6: API tests, README (problem, features, diagram, how to run, sample output); tag v1.0 | **Machine learning** (2 h): Lab: decision tree depth vs validation error plot (overfitting demo) |
| Sun 31 Jan | **GenAI** (2 h): Assignment: retrieval mini-eval: 15 questions, automatic hit rate @3 | **Interview & career** (2 h): Weekly test 7 + mock (Project 1 deep dive); plan Week 8 |

#### Week 8: 1 Feb to 7 Feb 2027 · scikit-learn workflow, evaluation basics; Project 2 starts

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 1 Feb | **Machine learning** (1 h): Kaggle Intro to ML: model validation, underfitting and overfitting, random forests | **GenAI** (1 h): Read Hamel Husain 'Your AI Product Needs Evals'; notes on tests, human review, LLM-as-judge |
| Tue 2 Feb | **Machine learning** (1 h): Kaggle Intermediate ML: pipelines + cross-validation | **GenAI** (1 h): RAG metrics: hit rate, MRR, recall@k, faithfulness, answer relevancy; judge biases |
| Wed 3 Feb | **DSA** (1 h): Binary Search: Koko Eating Bananas, Find Minimum in Rotated Sorted Array | **Project** (1 h): P2 M1: collect public docs (nuScenes, nuImages, Waymo labeling specs) as markdown; repo 'guidebot' |
| Thu 4 Feb | **Machine learning** (1 h): Lab: scikit-learn Pipeline on Telco churn (preprocessing + logistic regression + 5-fold CV) | **GenAI** (1 h): LLM-as-judge prompt: 1–5 rubric, JSON output; test on 10 answers you rated yourself |
| Fri 5 Feb | **SQL** (1 h): Take the HackerRank SQL (Intermediate) certificate (35 min); review | **Interview & career** (1 h): Speak 'How do you evaluate an LLM app?'; apply to 3 bridge + 2 data-tooling roles |
| Sat 6 Feb | **Project** (2 h): P2 M1: ingestion pipeline: load, clean, chunk (2 settings), embed, store in Chroma | **Python** (2 h): `async`/`await` and `asyncio.gather` for parallel LLM calls (batch evaluation) |
| Sun 7 Feb | **Project** (2 h): P2 M1: CLI 'guidebot search' that prints the top-3 chunks | **Interview & career** (2 h): Month 2 assessment + full mock 1 (45 min: HR, Python, SQL, Project 1) |

### Month 3 (Weeks 9–12, 8 Feb to 7 Mar 2027): ML core and LLM evaluation; Project 2 MVP

#### Week 9: 8 Feb to 14 Feb 2027 · Trees and ensembles; Project 2 retrieval and answers

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 8 Feb | **Machine learning** (1 h): StatQuest: Decision Trees and Gini impurity | **GenAI** (1 h): DeepEval RAG quickstart: install, set a judge model (local or Gemini), run 1 test case |
| Tue 9 Feb | **Machine learning** (1 h): StatQuest: Random Forests; Kaggle Intermediate ML XGBoost lesson | **Project** (1 h): P2 M2: retrieval function; compare k = 3 and k = 5 |
| Wed 10 Feb | **DSA** (1 h): Trees: Maximum Depth of Binary Tree, Invert Binary Tree | **Project** (1 h): P2 M2: answer generation with citations (LangChain + Ollama or Gemini) |
| Thu 11 Feb | **Machine learning** (1 h): Lab: Telco churn: random forest and XGBoost vs logistic regression (ROC-AUC, F1) | **GenAI** (1 h): Grounded-answer prompt + refusal when the answer is not in the context; test 10 questions |
| Fri 12 Feb | **DSA** (1 h): Trees: Same Tree, Subtree of Another Tree | **Interview & career** (1 h): Speak tree and ensemble answers; apply to 3 roles |
| Sat 13 Feb | **Project** (2 h): P2 M3: golden dataset: 40 Q&A pairs from the docs + 10 unanswerable questions | **Machine learning** (2 h): ML mini-project start (repo 'ml-practice'): Telco EDA, baseline, metric choice |
| Sun 14 Feb | **Project** (2 h): P2 M3: retrieval eval script: hit rate@k and MRR for 2 chunk settings | **Interview & career** (2 h): Weekly test 9 + mock; plan Week 10 |

#### Week 10: 15 Feb to 21 Feb 2027 · Unsupervised basics, regularization; Project 2 answer evaluation

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 15 Feb | **Machine learning** (1 h): StatQuest: K-means clustering and PCA (main ideas) | **GenAI** (1 h): DeepEval metrics: faithfulness, answer relevancy, contextual precision and recall; G-Eval rubric |
| Tue 16 Feb | **Machine learning** (1 h): StatQuest: bias and variance; Ridge (L2) and Lasso (L1) regularization | **Project** (1 h): P2 M4: run DeepEval on the 40 golden questions; save scores |
| Wed 17 Feb | **DSA** (1 h): Trees: Level Order Traversal (BFS), Lowest Common Ancestor of a BST | **Project** (1 h): P2 M4: rate 30 answers yourself with your Innodata-style rubric |
| Thu 18 Feb | **Machine learning** (1 h): Lab: class imbalance: class weights, threshold tuning, precision-recall curve | **GenAI** (1 h): Judge check: % agreement and Cohen's kappa between you and the LLM judge; read Hamel's LLM-judge post |
| Fri 19 Feb | **SQL** (1 h): 2 medium problems, timed (30 min) | **Interview & career** (1 h): Speak 'Design a document Q&A bot'; apply to 3 roles |
| Sat 20 Feb | **Project** (2 h): P2 M4: experiment table: 3 settings (chunk size, k, hybrid BM25 + vector); pick the best with evidence | **Machine learning** (2 h): Mini-project: pipeline, cross-validation, model comparison table |
| Sun 21 Feb | **Project** (2 h): P2: README 'Evaluation results' section with tables and failure examples | **Interview & career** (2 h): Weekly test 10 + mock; plan Week 11 |

#### Week 11: 22 Feb to 28 Feb 2027 · ML mini-project done; Project 2 MVP; AI-evaluation applications start

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 22 Feb | **Machine learning** (1 h): Feature importance and permutation importance; explain a model in simple words | **GenAI** (1 h): Guardrails basics: prompt-injection tests, PII masking idea, refusal policy |
| Tue 23 Feb | **Machine learning** (1 h): Mini-project: final model, save with joblib, prediction script | **Project** (1 h): P2 M5: FastAPI backend: POST /ask, POST /ingest, GET /health |
| Wed 24 Feb | **DSA** (1 h): Heap: Kth Largest Element in an Array, Last Stone Weight (heapq) | **Project** (1 h): P2 M5: Gradio UI (question box, answer, sources) |
| Thu 25 Feb | **Machine learning** (1 h): Mini-project README: problem, data, metric choice, results, limits | **GenAI** (1 h): Add 10 prompt-injection and tricky questions to the golden set; measure |
| Fri 26 Feb | **DSA** (1 h): Heap: K Closest Points to Origin; redo 3 old problems | **Interview & career** (1 h): Practise the ML mini-project story; apply to 3 bridge + 3 AI-evaluation roles |
| Sat 27 Feb | **Project** (2 h): P2 M5: pytest tests for the API + 5 DeepEval tests run with pytest | **Machine learning** (2 h): Mini-project polish and push; write 5 interview Q&As about it |
| Sun 28 Feb | **Project** (2 h): P2: record a 2-minute demo video; update README; tag v0.9 (MVP) | **Interview & career** (2 h): Weekly test 11 + mock; plan Week 12 |

#### Week 12: 1 Mar to 7 Mar 2027 · Neural network basics, Docker; junior AI engineer applications start

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 1 Mar | **Machine learning** (1 h): MLCC Neural networks: nodes, hidden layers, activation functions | **Engineering** (1 h): KodeKloud Docker course: images, containers, run, ports, volumes |
| Tue 2 Mar | **Machine learning** (1 h): 3Blue1Brown neural networks, chapters 1–2 (structure, gradient descent) | **Project** (1 h): P2: Dockerfile for the API; run it locally |
| Wed 3 Mar | **DSA** (1 h): Timed practice: 3 mixed problems (certificate preparation) | **Engineering** (1 h): Docker: Dockerfile best practices, `.dockerignore`, env variables, docker compose |
| Thu 4 Mar | **Machine learning** (1 h): 3Blue1Brown chapters 3–4 (backpropagation intuition) | **Project** (1 h): P2: docker compose (API + Chroma volume + model settings in .env) |
| Fri 5 Mar | **SQL** (1 h): Mixed review: 3 problems | **Interview & career** (1 h): Resume v2 (P1, P2, certificates); apply to 5 junior AI engineer or GenAI roles |
| Sat 6 Mar | **DSA** (2 h): Take the HackerRank Problem Solving (Basic) certificate; review | **Project** (2 h): P1 in Docker too; fix README run steps for both projects |
| Sun 7 Mar | **Revision** (2 h): Revision: ML (Month 3 concepts, flash review) | **Interview & career** (2 h): Month 3 assessment + full mock 2 (60 min: technical, Project 2 deep dive, HR) |

### Month 4 (Weeks 13–16, 8 Mar to 4 Apr 2027): Deep learning and engineering; Project 2 v1.0; Project 3 starts

#### Week 13: 8 Mar to 14 Mar 2027 · PyTorch basics; CI and logging

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 8 Mar | **Deep learning** (1 h): PyTorch 'Learn the Basics': Quickstart + Tensors | **Engineering** (1 h): GitHub Actions: workflow that runs ruff + pytest on every push (P1) |
| Tue 9 Mar | **Deep learning** (1 h): learnpytorch.io 00 Fundamentals: tensors, shapes, device | **Project** (1 h): P2: add GitHub Actions CI; status badge in README |
| Wed 10 Mar | **DSA** (1 h): Linked List: Reverse Linked List, Merge Two Sorted Lists | **Engineering** (1 h): Settings from environment variables (.env, pydantic-settings) in P2 |
| Thu 11 Mar | **Deep learning** (1 h): PyTorch: Datasets & DataLoaders, Build Model, Autograd | **Project** (1 h): P2: log each request (question, retrieved IDs, latency, tokens) to SQLite |
| Fri 12 Mar | **DSA** (1 h): Linked List: Linked List Cycle, Remove Nth Node From End | **Interview & career** (1 h): Speak PyTorch and Docker answers; apply to 5 roles |
| Sat 13 Mar | **Deep learning** (2 h): learnpytorch.io 01 Workflow: train a linear model end to end; save and load | **Project** (2 h): P2: SQL analysis of the request log (slowest questions, most refusals) |
| Sun 14 Mar | **Project** (2 h): P2 M6: online demo (free option if available) or recorded demo; final README | **Interview & career** (2 h): Weekly test 13 + mock; plan Week 14 |

#### Week 14: 15 Mar to 21 Mar 2027 · Neural network classification; Project 2 v1.0

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 15 Mar | **Deep learning** (1 h): learnpytorch.io 02 Classification: model, loss, optimizer, training loop | **Engineering** (1 h): Code quality: ruff, basic type checks with mypy; refactor P2 modules |
| Tue 16 Mar | **Deep learning** (1 h): Notes: activation functions, cross-entropy loss, SGD vs Adam | **Project** (1 h): P2: final evaluation run; v0.9 vs v1.0 metrics table |
| Wed 17 Mar | **DSA** (1 h): Mixed review: 2 medium problems, timed | **Engineering** (1 h): Architecture diagrams for P1 and P2 READMEs |
| Thu 18 Mar | **Deep learning** (1 h): learnpytorch.io 03 Computer vision part 1: FashionMNIST, DataLoader, baseline | **Project** (1 h): P2: tag v1.0; short LinkedIn post with the demo video and what you learned |
| Fri 19 Mar | **SQL** (1 h): Review set: 3 problems | **Interview & career** (1 h): Practise the 3-minute Project 2 deep dive; apply to 5 roles |
| Sat 20 Mar | **Deep learning** (2 h): learnpytorch.io 03 part 2: a small CNN (TinyVGG), train on CPU, evaluate | **Project** (2 h): Buffer: fix issues found in mocks; pin repos; tidy commit history |
| Sun 21 Mar | **Engineering** (2 h): Final engineering pass: P1 and P2 images build from scratch; CI green | **Interview & career** (2 h): Weekly test 14 + mock; plan Week 15 |

#### Week 15: 22 Mar to 28 Mar 2027 · CNNs and transfer learning; Project 3 data

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 22 Mar | **Deep learning** (1 h): Convolution intuition (link to your ECE Signals and Systems); CNN explainer video | **Computer vision** (1 h): OpenCV basics: read image and video, draw boxes, resize, color spaces |
| Tue 23 Mar | **Deep learning** (1 h): learnpytorch.io 04 Custom datasets: ImageFolder, transforms, augmentation | **Project** (1 h): P3 M1: download the Udacity Self Driving Car dataset (512x512, YOLO format); repo 'drivesight' |
| Wed 24 Mar | **DSA** (1 h): Graphs (BFS/DFS): Number of Islands | **Computer vision** (1 h): Annotation formats recap: YOLO txt, COCO JSON; the Ultralytics dataset YAML |
| Thu 25 Mar | **Deep learning** (1 h): learnpytorch.io 06 Transfer learning: pretrained model, freeze layers, fine-tune | **Project** (1 h): P3 M1: run LabelLens on the dataset; fix or drop broken labels; class report |
| Fri 26 Mar | **DSA** (1 h): Graphs: Max Area of Island | **Interview & career** (1 h): Speak CNN and transfer-learning answers; apply to 5 roles |
| Sat 27 Mar | **Deep learning** (2 h): Lab: finish the learnpytorch 06 transfer-learning notebook on CPU or Kaggle | **Project** (2 h): P3 M1: train/val/test split, dataset YAML, sample visualizations |
| Sun 28 Mar | **Computer vision** (2 h): Ultralytics quickstart: run pretrained YOLO26n on 20 driving images and a dashcam video | **Interview & career** (2 h): Weekly test 15 + mock; plan Week 16 |

#### Week 16: 29 Mar to 4 Apr 2027 · Transformer idea; detection metrics; first detector

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 29 Mar | **Deep learning** (1 h): 3Blue1Brown transformer and attention chapters; notes in simple words | **Computer vision** (1 h): Detection metrics: IoU, NMS, precision-recall curve, AP, mAP50 vs mAP50-95 |
| Tue 30 Mar | **Deep learning** (1 h): HF LLM Course chapter 1 (transformer models): skim + notes | **Project** (1 h): P3 M2: zero-shot baseline: pretrained YOLO on your val set (COCO-overlap classes); mAP |
| Wed 31 Mar | **DSA** (1 h): Mixed: 2 medium problems, timed | **Computer vision** (1 h): Read Ultralytics Train mode + fine-tuning guide; choose image size, epochs, batch |
| Thu 1 Apr | **Deep learning** (1 h): Notes: fine-tuning vs RAG vs prompting; LoRA at a high level | **Project** (1 h): P3 M2: first fine-tune run (Kaggle free GPU, or CPU on a small subset) |
| Fri 2 Apr | **SQL** (1 h): Review set: 3 problems | **Interview & career** (1 h): Speak transformer and detection answers; apply to 5 roles; shortlist CV roles |
| Sat 3 Apr | **Deep learning** (2 h): Write a 1-page 'training loop explained'; redo learnpytorch 02 exercise from memory | **Project** (2 h): P3 M2: evaluate run 1: per-class AP, confusion matrix, PR curves |
| Sun 4 Apr | **Revision** (2 h): Revision: deep learning and engineering (Month 4) | **Interview & career** (2 h): Month 4 assessment + full mock 3 (ML, DL, Project 2) |

### Month 5 (Weeks 17–20, 5 Apr to 2 May 2027): Computer vision and agents; Project 3 ships

#### Week 17: 5 Apr to 11 Apr 2027 · Detector experiments; tool calling

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 5 Apr | **Computer vision** (1 h): Augmentation for driving data: brightness, blur, mosaic; what helps small objects | **GenAI** (1 h): Tool calling: define a function tool and let the model call it |
| Tue 6 Apr | **Computer vision** (1 h): Ultralytics Val mode: metrics, confusion matrix, reading `results.csv` | **Project** (1 h): P3 M3: experiment 2: image size 640 vs 512, more epochs; results table |
| Wed 7 Apr | **DSA** (1 h): Intervals: Merge Intervals, Insert Interval | **Project** (1 h): P3 M3: experiment 3: help the rare class (traffic lights) |
| Thu 8 Apr | **Computer vision** (1 h): Small objects and class imbalance in detection: why traffic lights are hard | **GenAI** (1 h): LangChain agent with 2 tools: a calculator and your GuideBot search |
| Fri 9 Apr | **DSA** (1 h): Intervals: Non-overlapping Intervals; redo 2 old problems | **Interview & career** (1 h): Speak IoU, NMS and mAP answers; apply to 5 AI + 3 CV roles |
| Sat 10 Apr | **Project** (2 h): P3 M3: choose the best model; export to ONNX; measure CPU speed (ms per image) | **GenAI** (2 h): Lab: agent answers 'Which guideline covers X?' by calling GuideBot; log tool calls |
| Sun 11 Apr | **Computer vision** (2 h): Lab: FiftyOne quickstart: load val set + predictions; browse false positives and negatives | **Interview & career** (2 h): Weekly test 17 + mock; plan Week 18 |

#### Week 18: 12 Apr to 18 Apr 2027 · Error analysis and label fixes; LangGraph; CV applications start

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 12 Apr | **Computer vision** (1 h): FiftyOne 'Evaluating detections': `evaluate_detections`, TP/FP/FN per sample | **GenAI** (1 h): LangGraph overview: state, nodes, edges; build a 3-node graph |
| Tue 13 Apr | **Computer vision** (1 h): FiftyOne 'Finding detection mistakes': `compute_mistakenness`; likely label errors | **Project** (1 h): P3 M4: error analysis: 5 failure groups with examples (small, occluded, dark, truncated, rare) |
| Wed 14 Apr | **DSA** (1 h): Backtracking (light): Subsets, Combination Sum | **Project** (1 h): P3 M4: fix 50 label errors found by mistakenness; retrain; compare mAP |
| Thu 15 Apr | **Computer vision** (1 h): Tracking basics: Ultralytics track mode, IDs across frames, the MOTA idea | **GenAI** (1 h): LangGraph agentic RAG tutorial (retrieve or answer directly) |
| Fri 16 Apr | **SQL** (1 h): Review set: 3 problems | **Interview & career** (1 h): Practise the data-quality story (label errors vs mAP); apply to 5 AI + 3 CV roles |
| Sat 17 Apr | **Project** (2 h): P3 M4: error-analysis section in README with images and numbers | **GenAI** (2 h): Lab: agent mode in GuideBot behind a flag; 10 test questions with expected tool calls |
| Sun 18 Apr | **Computer vision** (2 h): Lab: track vehicles in a dashcam video; count line crossings; save the output video | **Interview & career** (2 h): Weekly test 18 + mock; plan Week 19 |

#### Week 19: 19 Apr to 25 Apr 2027 · Detection API and pre-labelling; MCP

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 19 Apr | **Computer vision** (1 h): Model-assisted pre-labelling: export predictions as COCO JSON for human review | **GenAI** (1 h): KodeKloud Crash Course: MCP for Beginners (first half): hosts, clients, servers, tools |
| Tue 20 Apr | **Computer vision** (1 h): FastAPI for images: upload, run the model, return JSON boxes; measure latency | **Project** (1 h): P3 M5: POST /detect endpoint + Gradio demo |
| Wed 21 Apr | **DSA** (1 h): Mixed: 2 medium problems, timed | **Project** (1 h): P3 M5: 'drivesight prelabel' command (folder of images to COCO JSON) |
| Thu 22 Apr | **Computer vision** (1 h): LiDAR basics: point clouds, the KITTI format, Open3D viewer (read and explore) | **GenAI** (1 h): Official MCP 'Build a server' tutorial (Python); run the example |
| Fri 23 Apr | **DSA** (1 h): Redo 4 old problems (spaced repetition) | **Interview & career** (1 h): Speak agent and MCP answers; apply to 5 AI + 3 CV roles |
| Sat 24 Apr | **Project** (2 h): P3 M5: Dockerfile + tests for /detect; CI | **GenAI** (2 h): Mini-project 4: LabelLens MCP server exposing `validate_annotations`; test with MCP Inspector |
| Sun 25 Apr | **Computer vision** (2 h): Stretch lab: show one KITTI LiDAR frame in Open3D; project points onto the camera image | **Interview & career** (2 h): Weekly test 19 + mock; plan Week 20 |

#### Week 20: 26 Apr to 2 May 2027 · Agent evaluation; Project 3 v1.0

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 26 Apr | **Computer vision** (1 h): Edge cases: list hard scenario types from your labelling work (general terms only) | **GenAI** (1 h): Agent evaluation: tool-call correctness, task success, steps, cost and latency |
| Tue 27 Apr | **Computer vision** (1 h): Perception validation idea: metrics by object size; regression tests for models | **Project** (1 h): P3 M6: mAP by object size (small, medium, large) |
| Wed 28 Apr | **DSA** (1 h): Mixed: 2 medium problems, timed | **Project** (1 h): P3 M6: README: metrics table, error analysis, demo GIF, limits |
| Thu 29 Apr | **Computer vision** (1 h): Write answers to 10 CV interview questions | **GenAI** (1 h): Connect the LabelLens MCP server to an agent; log one full run |
| Fri 30 Apr | **SQL** (1 h): Review set: 3 problems | **Interview & career** (1 h): Practise the 3-minute Project 3 story; apply to 5 AI + 5 CV roles |
| Sat 1 May | **Project** (2 h): P3 M6: final training run if needed; tag v1.0 | **GenAI** (2 h): Mini-project 4 README + 1-minute demo video |
| Sun 2 May | **Revision** (2 h): Revision: computer vision and agents (Month 5) | **Interview & career** (2 h): Month 5 assessment + full mock 4 (CV, agents, Project 3) |

### Month 6 (Weeks 21–24, 3 May to 30 May 2027): Polish, AI system design, interview intensive

#### Week 21: 3 May to 9 May 2027 · AI system design 1; portfolio polish

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 3 May | **AI system design** (1 h): Design a RAG system: parts, chunking, retrieval, caching, evaluation, monitoring, cost | **Project** (1 h): P3: final fixes; tag v1.0 if not done |
| Tue 4 May | **Revision** (1 h): Revision: ML, 20 questions spoken aloud (Section 10 bank) | **DSA** (1 h): 2 medium problems, timed (arrays and hashing) |
| Wed 5 May | **Interview & career** (1 h): Mock interview (technical, 45 min) with a peer or an AI voice mock | **Project** (1 h): GitHub profile README; pin 4 repos; make READMEs consistent |
| Thu 6 May | **AI system design** (1 h): Design an LLM evaluation pipeline: golden set, sampling, judge validation, dashboard | **SQL** (1 h): 3 problems, timed (30 min) |
| Fri 7 May | **Revision** (1 h): Revision: GenAI, 20 questions (RAG, evaluation, agents) | **Interview & career** (1 h): Resume v3; apply to 10 targeted roles (referrals first) |
| Sat 8 May | **Project** (2 h): Online demo for P2 or P3 (free option), or polish demo videos; architecture diagrams | **DSA** (2 h): Online-test simulation 1: 3 coding problems in 90 min, then review |
| Sun 9 May | **Revision** (2 h): Take-home simulation 1: FastAPI + LLM summarizer with tests, in 2 hours | **Interview & career** (2 h): Weekly test 21 + full mock; plan Week 22 |

#### Week 22: 10 May to 16 May 2027 · AI system design 2; HR rounds

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 10 May | **AI system design** (1 h): Design a perception data engine: collect, label, QA, train, evaluate, mine hard cases, relabel | **Project** (1 h): Write a short LinkedIn article on the Project 2 evaluation results |
| Tue 11 May | **Revision** (1 h): Revision: deep learning and CV, 20 questions | **DSA** (1 h): 2 medium problems, timed (trees and graphs) |
| Wed 12 May | **Interview & career** (1 h): Mock interview: project deep dive (45 min) | **Project** (1 h): Polish Mini-project 4 (MCP): README and tests |
| Thu 13 May | **AI system design** (1 h): Reliability and cost: rate limits, retries, caching, fallbacks, model choice, latency | **SQL** (1 h): 3 problems, timed |
| Fri 14 May | **Revision** (1 h): Revision: Python and SQL, 20 questions | **Interview & career** (1 h): HR answers: salary, notice period, relocation, why this company; apply to 10 roles |
| Sat 15 May | **Project** (2 h): Final pass on all READMEs; 1-page portfolio summary (PDF) with demo links | **DSA** (2 h): Online-test simulation 2 |
| Sun 16 May | **Revision** (2 h): Take-home simulation 2: RAG over 5 PDFs with an eval script, in 2 hours | **Interview & career** (2 h): Weekly test 22 + full mock (HR + technical); plan Week 23 |

#### Week 23: 17 May to 23 May 2027 · Company-specific preparation; two mocks a week

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 17 May | **AI system design** (1 h): Practise one design on paper in 30 min, then explain it aloud | **Project** (1 h): Add one improvement to P2 or P3 that an interviewer asked about |
| Tue 18 May | **Revision** (1 h): Revision: ML, DL and CV definitions and formulas (cheat sheet v1) | **DSA** (1 h): 2 medium problems, timed |
| Wed 19 May | **Interview & career** (1 h): Mock interview 1 of the week (technical) | **Project** (1 h): Write a 3-minute live-demo script for each project |
| Thu 20 May | **AI system design** (1 h): Map 2 real job descriptions to your proof; research those 2 companies (products, AI use, interview format) | **SQL** (1 h): 3 problems, timed |
| Fri 21 May | **Revision** (1 h): Revision: top 40 questions from Section 10 | **Interview & career** (1 h): Mock interview 2 of the week (HR + behavioral); apply to 10 roles |
| Sat 22 May | **Project** (2 h): Final portfolio check: links, demos, screenshots, CI badges | **DSA** (2 h): Online-test simulation 3 |
| Sun 23 May | **Revision** (2 h): Revision: your 20 weakest interview questions from mock feedback, spoken aloud | **Interview & career** (2 h): Weekly test 23 + full mock; plan Week 24 |

#### Week 24: 24 May to 30 May 2027 · Final assessment and your next 90 days

| Day | Block 1 | Block 2 |
| --- | --- | --- |
| Mon 24 May | **AI system design** (1 h): Review your 3 designs (RAG, eval pipeline, data engine); 1-page cheat sheet | **Project** (1 h): Final README review; update the project lines on your resume with final metrics |
| Tue 25 May | **Revision** (1 h): Revision: ML and DL cheat sheet | **DSA** (1 h): 2 problems, timed (mixed) |
| Wed 26 May | **Interview & career** (1 h): Final mock interview 1 (technical, 60 min) | **Project** (1 h): Record final 2-minute demo videos for all projects |
| Thu 27 May | **AI system design** (1 h): Mock system design (30 min) with feedback | **SQL** (1 h): Final SQL test: 4 problems in 40 min |
| Fri 28 May | **Revision** (1 h): Revision: GenAI and CV | **Interview & career** (1 h): Final mock interview 2 (HR); apply to 10 roles; follow up on pending ones |
| Sat 29 May | **DSA** (2 h): Final coding assessment: 3 problems in 90 min | **Revision** (2 h): Retrospective + next-90-days plan (advanced topics list) |
| Sun 30 May | **Revision** (2 h): Final 6-month written assessment (90 min, all tracks) | **Interview & career** (2 h): Final full mock (60 min); set your weekly job-search routine |

## 7. Learning Resources

Each subject has **one main resource and at most one helper**, all free except your KodeKloud subscription. Study only the parts listed; skip the rest until after your first job. Links were checked on 12 December 2026; course pages sometimes move, so search the resource name if a link breaks.

### Python and problem solving

| Resource | Exactly what to study | Weeks |
| --- | --- | --- |
| [HackerRank Skills Certification](https://www.hackerrank.com/skills-verification) | Python (Basic) test: 2 problems in 90 minutes (Week 4). Problem Solving (Basic) (Week 12). Use HackerRank's Python practice track for the Week 1 diagnostic. | 1, 4, 12 |
| [Official Python Tutorial](https://docs.python.org/3/tutorial/) | Reference only: sections 5 (Data Structures), 8 (Errors and Exceptions), 9 (Classes, including Iterators and Generators), 12 (Virtual Environments) | 1–4 |
| [KodeKloud free Python labs](https://kodekloud.com/pages/free-labs/python) | Only the labs for topics you failed in the Week 1 diagnostic. Skip beginner videos. | 1–3 |
| [NeetCode roadmap](https://neetcode.io/roadmap) | NeetCode 150, in this order: Arrays & Hashing, Two Pointers, Sliding Window, Stack, Binary Search, Linked List, Trees, Heap, Intervals, Graphs (first 2), Backtracking (first 2). Try 20 minutes before watching the solution video. | 1–24 |

### SQL and data handling

| Resource | Exactly what to study | Weeks |
| --- | --- | --- |
| [LeetCode Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) | All 7 sections in order: Select, Basic Joins, Basic Aggregate Functions, Sorting and Grouping, Advanced Select and Joins, Subqueries, Advanced String Functions / Regex / Clause | 1–16 |
| [PostgreSQL tutorial: Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html) | The whole page | 4 |
| [techTFQ: SQL Window Function, Part 1](https://techtfq.squarespace.com/blog/sql-window-function-part1-sql-queries-tutorial) | The video: RANK, DENSE\_RANK, ROW\_NUMBER, LEAD, LAG | 4 |
| HackerRank SQL certificates (same link as above) | SQL (Basic) in Week 4; SQL (Intermediate), a 35-minute test, in Week 8 | 4, 8 |
| [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html) | Creating arrays, shape and reshape, indexing, basic operations, broadcasting | 5 |
| [Kaggle Learn: Pandas](https://www.kaggle.com/learn/pandas) | All 6 lessons (free certificate) | 5–6 |

### Machine learning

| Resource | Exactly what to study | Weeks |
| --- | --- | --- |
| [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) | Modules in order: Linear regression, Logistic regression, Classification, Working with numerical data, Working with categorical data, Datasets/generalization/overfitting, Neural networks. Do every interactive exercise. Skip the other modules for now. | 5–12 |
| [StatQuest video index](https://statquest.org/video-index/) | Only: A Gentle Introduction to ML, Cross Validation, Confusion Matrix, Bias and Variance, ROC and AUC, Gradient Descent, Decision Trees, Random Forests, Ridge and Lasso Regression, K-means, PCA (main ideas) | 5–10 |
| [Kaggle Learn: Intro to ML](https://www.kaggle.com/learn/intro-to-machine-learning) and [Intermediate ML](https://www.kaggle.com/learn/intermediate-machine-learning) | Intro: model validation, underfitting and overfitting, random forests. Intermediate: pipelines, cross-validation, XGBoost. | 8–9 |
| scikit-learn guide: [Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html), [Metrics](https://scikit-learn.org/stable/modules/model_evaluation.html), [Pipelines](https://scikit-learn.org/stable/modules/compose.html) | Reference while coding the labs | 8–11 |
| [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) | Data for the ML mini-project (7,043 customers, 21 columns) | 8–11 |

### Deep learning

| Resource | Exactly what to study | Weeks |
| --- | --- | --- |
| [PyTorch: Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) | Quickstart, Tensors, Datasets & DataLoaders, Build Model, Autograd, Optimization, Save & Load | 13 |
| [Learn PyTorch for Deep Learning (learnpytorch.io)](https://www.learnpytorch.io/) | Chapters 00 Fundamentals, 01 Workflow, 02 Classification, 03 Computer Vision, 04 Custom Datasets, 06 Transfer Learning. Skip 05 and 07–09 for now. | 13–16 |
| [3Blue1Brown: Neural networks](https://www.3blue1brown.com/topics/neural-networks) | Chapters 1–4 (Week 12); the transformer and attention chapters (Week 16) | 12, 16 |
| [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) | Chapter 1 only (transformer models). Chapters 2–3 later, if you move to fine-tuning. | 16 |

### GenAI, evaluation and agents

| Resource | Exactly what to study | Weeks |
| --- | --- | --- |
| [Karpathy: Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) | First 2 hours in Week 1 (data, tokens, training, inference, base vs assistant). The rest is optional. | 1 |
| [Gemini API docs](https://ai.google.dev/gemini-api/docs) | Quickstart, Prompting strategies, Structured output, Function calling, Rate limits. The free tier has lower limits, and Google may use free-tier data to improve its products, so never send confidential data. | 1–4, 17 |
| [Ollama](https://ollama.com) + [ollama-python](https://github.com/ollama/ollama-python) | Install, pull one small instruct model (3–4B parameters), chat and structured output from Python | 1, 3 |
| [sentence-transformers quickstart](https://sbert.net/docs/quickstart.html) + [Chroma docs](https://docs.trychroma.com/) | Embedding sentences and similarity; Chroma collections, adding documents with metadata, querying | 5–6 |
| [LangChain docs (Python)](https://docs.langchain.com/) | Quickstart; Models, Messages, Structured output, Tools, Agents; [Retrieval](https://docs.langchain.com/oss/python/langchain/retrieval); [Build a RAG agent](https://docs.langchain.com/oss/python/langchain/rag); LangGraph [agentic RAG](https://docs.langchain.com/oss/python/langgraph/agentic-rag) | 3, 7, 17–18 |
| Hamel Husain: [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/), [LLM-as-a-judge](https://hamel.dev/blog/posts/llm-judge/), [AI Evals FAQ](https://hamel.dev/blog/posts/evals-faq/) | Read the first two fully; use the FAQ as reference | 8, 10 |
| [DeepEval RAG quickstart](https://deepeval.com/docs/getting-started-rag) | Quickstart + metric pages for [Faithfulness](https://deepeval.com/docs/metrics-faithfulness), [Answer Relevancy](https://deepeval.com/docs/metrics-answer-relevancy), [Contextual Recall](https://deepeval.com/docs/metrics-contextual-recall); G-Eval for your own rubric | 9–11 |
| KodeKloud [Crash Course: MCP for Beginners](https://kodekloud.com/courses/crash-course-mcp-for-beginners) (free) + [MCP: Build a server](https://modelcontextprotocol.io/docs/develop/build-server) | The whole crash course; then the official Python server tutorial | 19–20 |
| KodeKloud [AI Agents Fundamentals](https://kodekloud.com/courses/ai-agents-fundamentals) (your subscription) | Optional extra labs on LangChain, RAG, vector databases, LangGraph and MCP if you want guided practice | 3–20 |

### Computer vision

| Resource | Exactly what to study | Weeks |
| --- | --- | --- |
| [Udacity Self Driving Car dataset (Roboflow)](https://public.roboflow.com/object-detection/self-driving-car) | 15,000 images, 11 classes, MIT licence; download the 512×512 version (about 580 MB) in COCO and YOLO formats | 2, 15 |
| [COCO data format](https://cocodataset.org/#format-data) | The "Object Detection" annotation format | 2 |
| [OpenCV-Python tutorials](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html) | GUI features (images, videos, drawing), Core operations, Changing colorspaces, Geometric transformations | 15 |
| [Ultralytics docs](https://docs.ultralytics.com/) | [Detect task and dataset format](https://docs.ultralytics.com/tasks/detect/), [Train mode](https://docs.ultralytics.com/modes/train/), [Fine-tuning guide](https://docs.ultralytics.com/guides/finetuning-guide), then Val, Predict, Track and Export modes | 15–19 |
| FiftyOne: [Evaluating object detections](https://docs.voxel51.com/tutorials/evaluate_detections.html), [Finding detection mistakes](https://docs.voxel51.com/tutorials/detection_mistakes.html) | Both tutorials, run on your own model's predictions | 17–18 |
| [Open3D point clouds](https://www.open3d.org/docs/release/tutorial/geometry/pointcloud.html) + [KITTI](https://www.cvlibs.net/datasets/kitti/) | Stretch only: load and view one LiDAR frame | 19 |
| Kaggle Notebooks | Free weekly GPU quota (about 30 hours; it varies) for training runs your laptop cannot finish | 16–20 |

### Engineering tools

| Resource | Exactly what to study | Weeks |
| --- | --- | --- |
| KodeKloud [GIT for Beginners](https://kodekloud.com/courses/git-for-beginners) + [Pro Git](https://git-scm.com/book/en/v2) | All KodeKloud lessons and labs; Pro Git chapters 2–3 as reference | 1–2 |
| KodeKloud [Crash Course: Linux for Absolute Beginners](https://kodekloud.com/courses/crash-course-linux-for-absolute-beginners) (free) | The whole crash course | 1 |
| [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) | First Steps, Path Parameters, Query Parameters, Request Body, Response Model, Handling Errors, Request Files, Testing, Bigger Applications | 4, 7, 11 |
| [pytest: Get started](https://docs.pytest.org/en/stable/getting-started.html) | The whole page | 3 |
| KodeKloud [Docker Training Course for the Absolute Beginner](https://kodekloud.com/courses/docker-training-course-for-the-absolute-beginner) (free) | Up to and including Docker Compose | 12 |
| [GitHub Actions: Building and testing Python](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) | The "Python application" workflow with pytest | 13 |
| [Gradio quickstart](https://www.gradio.app/guides/quickstart) | Interface and Blocks basics for demos | 11, 19 |
| [Hugging Face Spaces overview](https://huggingface.co/docs/hub/spaces-overview) | Free personal accounts can host up to 2 Gradio Spaces on ZeroGPU; CPU and Docker Spaces need a paid plan. If that does not fit, publish a 2-minute demo video instead. | 13, 21 |

### Interviews and English

| Resource | Exactly what to study | Weeks |
| --- | --- | --- |
| [Machine Learning Interviews Book (Chip Huyen)](https://huyenchip.com/ml-interviews-book/) | Part I (jobs and the interview process); ML fundamentals questions in Part II | 9–24 |
| An AI voice assistant | Weekly mock interviews with the prompt in Section 10 | 1–24 |
| [BBC Learning English](https://www.bbc.co.uk/learningenglish/) | Optional "6 Minute English" while commuting (not counted in your 18 hours) | 1–24 |

## 8. Weekly Practical Assignments

Every week ends with **one hands-on deliverable pushed to GitHub**. The "Done when" column is your pass/fail check; if it fails, finish it in the next week's first project block.

Use five repos: `ai-learning-log` (one folder per week for labs and notes), `labellens` (P1), `ml-practice` (ML labs and mini-project), `guidebot` (P2) and `drivesight` (P3).

| Week | Assignment | Deliverable | Done when |
| --- | --- | --- | --- |
| 1 | LLM response rater v0: send 10 prompts to Gemini and a local Ollama model; rate each answer with your own rubric (accuracy, relevance, guideline compliance) | `ai-learning-log/week01`: script, `responses.json`, `ratings.csv`, 5-line findings | 20 answers saved; every rating has a one-line reason; the script runs with one command |
| 2 | `BoundingBox` class + P1 M1 `stats` command | `labellens`: models, CLI, histogram image | `labellens stats` prints images, boxes and boxes per class for COCO and YOLO files |
| 3 | P1 M2 validation rules + first tests | `labellens`: validators, `issues.csv`, 5 tests | All 6 rules catch errors you planted on purpose; tests pass |
| 4 | `POST /rate` FastAPI endpoint for your LLM grader; P1 conversion + test suite | `week04` folder; `labellens` tests | API returns valid JSON for 5 sample requests; 15+ tests pass; Python (Basic) and SQL (Basic) certificates on your profile |
| 5 | Semantic search over 50 sentences; P1 "annotator B" generator + precision, recall, F1 | `week05`; `labellens` agreement module | Top-3 results make sense for 10 test queries; agreement numbers match a hand check on 3 images |
| 6 | RAG from scratch (no framework) with citations; P1 SQLite reports | `week06`; `labellens` report queries | Answers cite their source; it says "I don't know" for 3 out-of-scope questions; 5 SQL reports run |
| 7 | Retrieval mini-eval; P1 v1.0 with API and README | `week07`; `labellens` tag v1.0 | Hit rate@3 reported for 15 questions; `POST /validate` works from a fresh clone using only the README |
| 8 | Telco churn pipeline with 5-fold cross-validation; LLM-as-judge prompt; P2 ingestion | `ml-practice`; `guidebot` ingestion | Mean ± standard deviation of the CV score reported; judge agrees with you on at least 7 of 10 answers (or you explain why not); the Chroma store builds |
| 9 | P2 cited answers + golden set (50 questions) + retrieval metrics | `guidebot`: golden set, retrieval eval script | Hit rate@k and MRR table for 2 chunk settings |
| 10 | P2 answer evaluation: DeepEval scores + your 30 ratings + judge agreement | `guidebot`: answer eval script, results folder | Faithfulness and relevancy saved; % agreement and Cohen's kappa reported; best setting chosen with evidence |
| 11 | P2 MVP (API + Gradio + tests); ML mini-project finished | `guidebot` v0.9; `ml-practice` README | 2-minute demo video; tests pass; the README explains why you chose your metric |
| 12 | Docker Compose for P2; Docker for P1; Problem Solving (Basic) certificate | `docker-compose.yml`, Dockerfiles | `docker compose up` works on another computer (ask a friend to try) |
| 13 | CI for P1 and P2; first PyTorch model trained; P2 request logging | `.github/workflows` in both repos; `week13` | CI badge green; training loss goes down; the log table has 20 requests |
| 14 | P2 v1.0 release; CNN on FashionMNIST | `guidebot` v1.0; `week14` | v0.9 vs v1.0 metrics table; CNN test accuracy reported; LinkedIn post published |
| 15 | Transfer-learning lab; P3 dataset QA with LabelLens; YOLO predictions on a video | `week15`; `drivesight` data report | The report lists the label issues found and what you fixed; output video saved |
| 16 | P3 baseline + first fine-tune | `drivesight` results for run 1 | Table: zero-shot vs fine-tuned mAP50 and mAP50-95, per class |
| 17 | Detector experiments + ONNX speed; agent with 2 tools | `drivesight` experiments page; `guidebot` agent | 3 runs compared in one table; ms per image on your CPU; the agent picks the right tool in 8 of 10 questions |
| 18 | Error analysis + label fixes + retrain; tracking video | `drivesight` error-analysis page; `week18` | 5 failure groups with example images; mAP before and after the label fixes; vehicle-count video |
| 19 | `POST /detect` API + Gradio + pre-label export; LabelLens MCP server | `drivesight` API; `labellens` MCP server | Pre-label output is valid COCO JSON; MCP Inspector lists and runs `validate_annotations` |
| 20 | P3 v1.0; agent connected to the MCP server; agent evaluation | `drivesight` v1.0; MCP demo | README with metrics, error analysis and demo GIF; one logged agent run from question to answer |
| 21 | RAG system design write-up; GitHub profile; take-home simulation 1 | `designs/rag.md`; profile README | The design fits on 1 page with a diagram; the take-home is finished in 2 hours with tests |
| 22 | Data-engine design; take-home simulation 2; portfolio summary | `designs/data_engine.md`; portfolio PDF | 1-page PDF links all repos and demos |
| 23 | Map 2 real job descriptions to your proof; 3-minute demo scripts | `career/jd_map.md` | Every job-description line maps to a project, a certificate or a "learning now" note |
| 24 | Final assessment; next-90-days plan | `ai-learning-log/final` | Final scores in your tracker; the plan lists 3 advanced topics with dates |

**Rule for work data:** never put screenshots, guidelines, file names or examples from your Meta or NVIDIA projects into any repo, prompt or demo. Use only public datasets and public documents. NDA-va respect pannunga.

## 9. Portfolio Projects

Three main projects tell one story: **"I make AI data and AI systems measurable, and I can build the tools."** Each runs on a normal laptop with free tools (Kaggle's free GPU only for detector training). Two small projects add classical ML and agents.

| Project | Proves | Weeks | Release |
| --- | --- | --- | --- |
| P1 LabelLens: annotation QA toolkit | Python, SQL, FastAPI, testing, CV data formats | 2–7 | v1.0 in Week 7 |
| P2 GuideBot: RAG assistant + evaluation suite | GenAI apps, LLM evaluation, Docker, CI | 8–14 | MVP Week 11, v1.0 Week 14 |
| P3 DriveSight: traffic detection + error analysis | Deep learning, computer vision, data-centric ML | 15–21 | v1.0 in Week 20 |
| ML mini-project: customer churn | Classical ML and metric choice | 8–11 | Week 11 |
| Mini-project 4: LabelLens MCP server + agent | Agents, tool calling, MCP | 19–20 | Week 20 |

### P1 · LabelLens: annotation QA and dataset analytics toolkit

- **Why it is useful:** bad labels limit every model, and annotation teams spend a lot of time on manual QA. LabelLens automates common checks and shows Python, SQL, FastAPI and testing on a domain you know. You reuse it in P3.
- **Skills and tools:** Python (dataclasses, CLI, files), COCO and YOLO formats, IoU, pandas, SQLite, matplotlib, FastAPI, pytest, Git.
- **Start:** Week 2. **Release:** v1.0 in Week 7 (Docker in Week 12, CI in Week 13).
- **Milestones:**
  1. M1 (Week 2): parse COCO JSON and YOLO text labels; `stats` command; box-size histogram.
  2. M2 (Week 3): 6 rules: box outside the image, zero area, tiny box, duplicate box (same class, IoU > 0.9), unknown class, image without labels; output `issues.csv`.
  3. M3 (Week 4): IoU utility; COCO ↔ YOLO conversion; 15+ pytest tests; CLI.
  4. M4 (Weeks 5–6): annotator agreement: make a noisy "annotator B" copy, match boxes by IoU, report precision, recall, F1 and Cohen's kappa.
  5. M5 (Week 6): store results in SQLite; 5 SQL reports (issues per class, worst images, agreement per class).
  6. M6 (Week 7): FastAPI `POST /validate` and `GET /health`; README with diagram and screenshots; tag v1.0.
- **Final output:** a repo with CLI, API, tests and a sample QA report with before/after examples.
- **Interview explanation:** "In annotation work, quality checks take a lot of time. I built LabelLens to automate common checks. It reads COCO or YOLO label files and finds problems like boxes outside the image, duplicate boxes and unknown classes. It can also compare two annotators: it matches boxes by IoU and reports precision, recall and Cohen's kappa. Results go into SQLite for SQL reports, and it has a FastAPI endpoint and over 15 tests. Later I used it to clean the dataset for my detection project."

### P2 · GuideBot: RAG assistant for annotation guidelines, with an evaluation suite

- **Why it is useful:** annotators search long guideline documents every day, so a cited Q&A assistant is a realistic internal tool. Most beginner RAG demos are never measured. Yours has a golden dataset, retrieval metrics, LLM-as-judge scores and a check of the judge against your own ratings: the same skills AI evaluation job posts ask for.
- **Data:** public documents only: [nuScenes annotator instructions](https://github.com/nutonomy/nuscenes-devkit/blob/master/docs/instructions_nuscenes.md), [nuImages annotator instructions](https://github.com/nutonomy/nuscenes-devkit/blob/master/docs/instructions_nuimages.md), [Waymo Open Dataset labeling specifications](https://github.com/waymo-research/waymo-open-dataset/blob/master/docs/labeling_specifications.md) and public dataset READMEs. Never client guidelines.
- **Skills and tools:** sentence-transformers, Chroma, LangChain, Ollama or the Gemini free tier, DeepEval, pandas, FastAPI, Gradio, pytest, Docker, GitHub Actions.
- **Start:** Week 8. **Releases:** MVP (v0.9) in Week 11, v1.0 in Week 14; agent mode in Weeks 17–18.
- **Milestones:**
  1. M1 (Week 8): collect 10–20 public documents; clean to markdown; chunk with 2 settings; embed; store in Chroma; `guidebot search`.
  2. M2 (Week 9): answers with citations (document + section); refuse when the answer is not in the documents.
  3. M3 (Week 9): golden dataset of 40 answerable + 10 unanswerable questions; retrieval evaluation (hit rate@k, MRR).
  4. M4 (Week 10): answer evaluation with DeepEval (faithfulness, answer relevancy) + 30 answers rated by you; judge–human agreement; experiment table for 3 settings.
  5. M5 (Week 11): FastAPI (`/ask`, `/ingest`, `/health`), Gradio UI, tests (API + 5 DeepEval tests), prompt-injection cases, demo video.
  6. M6 (Weeks 12–14): Docker Compose, CI, request logging to SQLite, v0.9 vs v1.0 evaluation table, v1.0 release.
- **Final output:** a repo whose README shows the architecture, the evaluation tables, failure examples and a demo video; it runs with `docker compose up`.
- **Interview explanation:** "GuideBot answers questions about public autonomous-driving annotation guidelines, with citations. I built the RAG pipeline with sentence-transformers, Chroma and LangChain. Because of my LLM evaluation work at Innodata, I focused on measuring quality. I wrote 50 test questions, measured retrieval with hit rate and MRR, and scored answers for faithfulness with DeepEval. I also rated 30 answers myself and checked how often the LLM judge agreed with me. Changing \[the setting you changed\] improved \[the metric\] from \[your number\] to \[your number\]."

### P3 · DriveSight: traffic object detection with data-centric error analysis

- **Why it is useful:** it shows the full path from labelled data to a trained, measured and served detector, on a domain you already know. The label-fixing step links your annotation skill directly to model quality, which perception data and validation teams care about.
- **Data:** the [Udacity Self Driving Car dataset](https://public.roboflow.com/object-detection/self-driving-car) (Roboflow's re-labelled version, 11 classes, 512×512 download).
- **Skills and tools:** PyTorch basics, Ultralytics YOLO (YOLO26n), OpenCV, IoU/NMS/mAP, FiftyOne, ONNX, FastAPI, Gradio, Docker, Kaggle's free GPU.
- **Start:** Week 15. **Release:** v1.0 in Week 20.
- **Milestones:**
  1. M1 (Week 15): download; QA with LabelLens; train/val/test split; dataset YAML.
  2. M2 (Week 16): zero-shot baseline with the pretrained model; first fine-tune; per-class AP.
  3. M3 (Week 17): experiments (image size, epochs, help for the rare class); best model; ONNX export; CPU speed.
  4. M4 (Week 18): FiftyOne error analysis (5 failure groups); `compute_mistakenness` to find likely label errors; fix 50; retrain; compare mAP.
  5. M5 (Week 19): `POST /detect` + Gradio demo; `prelabel` command that writes COCO JSON for human review; Docker and tests.
  6. M6 (Week 20): mAP by object size; README with metrics, error analysis, demo GIF and limits; v1.0.
  7. Stretch: vehicle tracking and counting video (Week 18); KITTI LiDAR viewer (Week 19).
- **Final output:** a repo with training scripts, results tables, an error-analysis report with images, an API with demo, and a pre-labelling tool.
- **Interview explanation:** "I fine-tuned a YOLO detector on a public driving dataset with 11 classes, like cars, pedestrians and traffic lights. First I checked the labels with my own LabelLens tool. After training, I used FiftyOne to group the model's errors, for example small distant objects and dark scenes. FiftyOne also helped me find likely label mistakes. After I fixed 50 of them and retrained, mAP changed from \[your number\] to \[your number\]. I also built a pre-labelling command, because model predictions can speed up human labelling."

### ML mini-project · Customer churn (Weeks 8–11)

- **Why:** proves classical ML basics for interviews: preprocessing, pipelines, cross-validation, class imbalance, metric choice and feature importance.
- **Output:** `ml-practice` repo with a model comparison table (logistic regression, random forest, XGBoost), the chosen metric with reasons, a saved model and a prediction script.
- **Interview explanation:** "Most customers in this data do not leave, so accuracy alone is misleading. I used recall and ROC-AUC, compared three models with 5-fold cross-validation, and tuned the decision threshold for the business goal."

### Mini-project 4 · LabelLens MCP server + agent (Weeks 19–20)

- **Why:** MCP and agents appear more and more in AI engineer job posts; this shows you can connect your own tool to an LLM agent.
- **Output:** an MCP server exposing `validate_annotations` and `dataset_stats`, tested with MCP Inspector, plus one logged agent run and a README.
- **Interview explanation:** "I exposed my LabelLens checks as MCP tools, so an AI assistant can validate a label file by calling them. I tested the server with MCP Inspector and logged a full agent run."

### Every README follows one pattern

Problem → why it matters → demo GIF or video → architecture diagram → how to run (3 commands) → results table → what I learned → limits and next steps.

**Tamil note:** Ella numbers-um neenga run panni paatha real numbers-a irukkanum. Interview-la "idhai eppadi measure panneenga?"-nu kandippa kepanga.

## 10. Interview Preparation

Interview practice runs every week from Week 1: **speaking practice on Fridays (1 hour)** and **a weekly test plus a mock interview on Sundays (2 hours)**. By Week 24 you will have taken 24 weekly tests and about 30 mock interviews.

### Explain your experience honestly

Describe exactly what you did. Name Meta and NVIDIA only if your contract allows it; if you are unsure, say "a large social-media company's LLM project" and "a GPU company's autonomous-driving project". Never claim you trained or deployed the models.

**Tell me about yourself (about 60 seconds)**

> "Hi, I'm \[your name\]. I finished my B.E. in Electronics and Communication Engineering in 2024. For the last year I have worked in AI data and evaluation. At Innodata, on a Meta project, I evaluated responses from a large language model for accuracy, relevance and guideline compliance. Now at Randstad, on an NVIDIA autonomous-driving project, I label video and LiDAR-related data: obstacles, traffic signs and traffic lights. This work showed me that AI quality depends on data quality and good evaluation. To move into engineering, I have built three Python projects: a tool that checks annotation files automatically, a RAG assistant with an evaluation suite, and a traffic-object detector. I'm looking for a junior AI engineer role where I can build and evaluate AI systems."

In Weeks 1–6, replace the project sentence with: "I'm now building projects in Python, SQL and GenAI." Update it each time a project ships.

**Innodata (Meta project)**

> "At Innodata I worked on LLM response evaluation for Meta. For each task I read the prompt and the model's answer and checked it against detailed guidelines: Is it correct? Is it relevant? Does it follow the safety and style rules? I gave ratings and wrote short reasons for errors, and I also reviewed prompts for quality. I learned to judge model outputs consistently and to spot common LLM failures, like hallucinations and ignored instructions. My role was evaluation and annotation; I did not train the models."

**Randstad (NVIDIA project)**

> "At Randstad I work as an AI video labeller on an NVIDIA autonomous-driving project. I annotate video and LiDAR-related data for perception: obstacles, traffic signs and traffic lights, following detailed guidelines and the project's quality process. I learned how perception datasets are built and why cases like occlusion, night scenes and small distant objects are hard. My work is on the data side; I don't build the models there."

**Why are you moving from annotation to development?**

> "Annotation taught me how AI works from the data side. I noticed that many checks done by hand could be automated with Python, and I enjoy that kind of problem-solving. So I started building tools and projects. I want a role where I build AI systems, and my data and evaluation experience helps me build them carefully."

**What is your weakness?**

> "My spoken English is still improving. I practise every week by recording my answers and doing mock interviews. When I'm not sure I understood a question, I ask the interviewer to repeat it, so that I answer the right thing."

**Why should we hire you?**

> "I bring something most freshers don't have: one year inside real AI projects, on both LLM evaluation and autonomous-driving data. I can also build: my projects show Python, SQL, FastAPI, RAG and model training, with tests and evaluation. I learn fast, and I measure my work."

| Say | Don't say |
| --- | --- |
| "I evaluated LLM responses against guidelines." | "I trained Meta's model." |
| "I annotate perception data on an NVIDIA project, through Randstad." | "I work at NVIDIA." |
| "In my own project, I built…" | Project work described as job experience |
| "I'm not sure, but I think…" | A confident guess |

### Speaking practice (every Friday, 1 hour)

1. Take the week's 5 questions from the plan below. Write each answer in 4–6 short sentences: **point → example → result**.
2. Speak each answer 3 times: reading it, then looking away, then recording it on your phone.
3. Listen once. Note one problem (speed, fillers like "umm" or "basically", unclear words); fix it and record again.
4. From Week 3, use the last 25 minutes for applications and LinkedIn.

Useful phrases:

- **To get time:** "That's a good question. Let me think for a moment."
- **To check:** "Do you mean X or Y?" / "Could you please repeat the question?"
- **To structure:** "There are two main reasons. First… Second…"
- **To give an example:** "For example, in my LabelLens project…"
- **To compare:** "The trade-off is…"
- **When you don't know:** "I haven't used that yet, but I know the idea: … I would learn it by …"

**Tamil note:** Grammar perfect-a irukkanum-nu avasiyam illa. Slow-a, clear-a pesunga; short sentences podhum.

### Sunday block (2 hours)

| Part | Minutes | What you do |
| --- | --- | --- |
| Weekly test | 45 | 10 short written questions on the week's topics + 2 coding problems (or 1 coding + 1 SQL) + 1 question answered aloud and recorded |
| Mock interview | 40 | 5 min self-intro and experience → 15 min technical questions (this week and earlier) → 10 min coding or SQL spoken aloud → 10 min project deep dive (from Week 7) |
| Review | 20 | Score the mock with the rubric below; list your 3 weakest answers |
| Plan | 15 | Check the coming week's timetable; move any unfinished task into a named slot |

Make the weekly test with an AI assistant from the week's topic list, or use the quizzes in MLCC and Kaggle Learn. **Pass mark: 70%.** Below 70%, redo the weak topic in the next week's first block on that subject.

**Who interviews you:** an AI voice assistant every week; a friend or peer at least twice a month from Week 8; two mocks a week from Week 21. Paste this prompt into the assistant:

> "Act as an interviewer for a junior AI engineer role in India. Ask me one question at a time about: \[this week's topics\]. Wait for my answer. After each answer give: (1) a score from 1 to 5, (2) what was correct or missing, (3) one English or clarity fix, (4) a model answer in simple English, under 80 words. After 8 questions, list my top 3 improvements."

**Mock scoring rubric (each 1–5, total 20):** content is correct · structure is point → example → result · clear English · calm pace and confidence. Targets: 12/20 by Week 8, 14/20 by Week 12, 16/20 by Week 20.

### Coding interview method (use it in every DSA block)

1. Repeat the problem in your own words; ask about input size and edge cases.
2. Work through one small example by hand.
3. Say the simple (brute-force) solution and its time complexity.
4. Improve it (hash map, two pointers, sliding window, stack, binary search) and state the new complexity.
5. Write the code while explaining each step aloud.
6. Test with your example and 2 edge cases (empty input, one element, duplicates).

Speak aloud even when you practise alone: online tests are silent, but live coding rounds judge your explanation as much as your code.

### Weekly question plan

Speak these 5 questions on Friday and include them in Sunday's test and mock. Model answers for the technical ones are in the answer bank below.

| Week | Questions to practise | Coding focus |
| --- | --- | --- |
| 1 | Tell me about yourself · Explain your Innodata work · What is an LLM? · What is a token? · List vs tuple | Arrays & hashing; SQL SELECT |
| 2 | Explain your NVIDIA work · What is temperature? · What is a hallucination and how do you reduce it? · Class vs object · INNER vs LEFT JOIN | Arrays & hashing; SQL joins |
| 3 | Why move from annotation to development? · Generator · Decorator · WHERE vs HAVING · What is LangChain for? | Two pointers; CTEs |
| 4 | REST API, GET vs POST · Why FastAPI and Pydantic? · Window function · ROW\_NUMBER vs RANK vs DENSE\_RANK · Mutable vs immutable | Sliding window; window functions |
| 5 | Supervised vs unsupervised · Regression vs classification · Gradient descent · Embedding · Cosine similarity | Stack; window functions |
| 6 | Precision vs recall · Confusion matrix · ROC-AUC · What is RAG? · How do you choose chunk size? | Stack; joins + windows |
| 7 | Explain Project 1 (2 min) · Overfitting · Train/validation/test · One-hot encoding · IoU | Binary search; interview SQL |
| 8 | How do you evaluate an LLM app? · LLM-as-judge risks · Cross-validation · Why scikit-learn pipelines? · SQL index | Binary search; SQL certificate |
| 9 | How does a decision tree split? · Random forest vs boosting · Vector database · Making RAG say "I don't know" · Second-highest salary (SQL) | Trees (DFS) |
| 10 | Bias–variance · L1 vs L2 · K-means · Design a document Q&A bot · How did you check your LLM judge? | Trees (BFS); timed SQL |
| 11 | Imbalanced data · Feature importance · Explain the ML mini-project · Prompt injection · Guardrails | Heap |
| 12 | Neural network · Why activation functions? · Backpropagation · Docker image vs container · Self-intro v2 with projects | Mixed (certificate) |
| 13 | Tensor · PyTorch training loop · Epoch, batch, learning rate · What is CI? · Keeping API keys secret | Linked list |
| 14 | Cross-entropy · SGD vs Adam · Explain Project 2 (3 min) · What would you improve in Project 2? · Git merge vs rebase | Mixed; SQL review |
| 15 | CNN · Convolution (your ECE link) · Transfer learning · Data augmentation · Classification vs detection vs segmentation | Graphs (BFS/DFS) |
| 16 | Attention (simple) · Fine-tuning vs RAG vs prompting · NMS · mAP50 vs mAP50-95 · LoRA (high level) | Mixed; SQL review |
| 17 | Why small objects are hard · Class imbalance in detection · Tool calling · Faster CPU inference · An experiment you ran | Intervals |
| 18 | How label errors affect a model · How you found label mistakes · Tracking · LangGraph · A time you found a mistake in your own work | Backtracking (light) |
| 19 | MCP · MCP vs RAG · Camera vs LiDAR · Model-assisted labelling · Serving a model with an API | Spaced repetition |
| 20 | Evaluating an agent · Explain Project 3 (3 min) · Perception regression test · Edge cases in driving data · A time you learned something fast | Mixed; SQL review |
| 21 | Design a RAG system · Design an evaluation pipeline · Walk me through your GitHub · Salary expectation · Your questions for the interviewer | Online-test simulation |
| 22 | Design a perception data engine · Cutting LLM cost and latency · Notice period and relocation · Why this company? · Hardest problem in your projects | Trees and graphs, timed |
| 23 | Company-specific questions · Your weakest mock topic · Live project demo · A disagreement you handled · Where will you be in 3 years? | Online-test simulation |
| 24 | Final mixed set: the top 40 from the answer bank | Final assessments |

### Answer bank in simple English

Learn the idea, not the exact words. Add one example from your own projects to each answer.

#### Python

| Question | Simple answer |
| --- | --- |
| List vs tuple? | A list can change after you create it; a tuple cannot. I use a list for a collection that changes and a tuple for fixed data, like a box (x, y, w, h). Tuples can be dictionary keys; lists cannot. |
| Mutable vs immutable? | Mutable objects change in place: lists, dictionaries, sets. Immutable objects cannot: numbers, strings, tuples. A function can change a list you pass into it, so I copy it when I need the original. |
| What is a generator? | A generator gives values one at a time with `yield`, instead of building a full list in memory. I use one to read a large annotation file line by line. |
| What is a decorator? | A decorator wraps a function to add behaviour without changing its code. Example: a `@timer` decorator that prints run time. FastAPI uses decorators like `@app.get` to register routes. |
| How do you handle errors? | I put risky code in `try`, catch specific errors in `except`, and clean up in `finally`. I avoid catching every exception, because that hides real bugs. |
| Why a virtual environment? | It keeps each project's packages separate, so versions don't clash. I create one per project and list packages in `requirements.txt`. |

#### SQL

| Question | Simple answer |
| --- | --- |
| INNER vs LEFT JOIN? | INNER JOIN returns only rows that match in both tables. LEFT JOIN returns every row from the left table, with NULLs where there is no match; for example, all images, including images with no labels. |
| WHERE vs HAVING? | WHERE filters rows before grouping; HAVING filters groups after GROUP BY. Example: classes with more than 100 boxes need `HAVING COUNT(*) > 100`. |
| What is a window function? | It calculates across related rows but keeps every row, unlike GROUP BY. Example: rank annotators by accuracy inside each project with `RANK() OVER (PARTITION BY project ORDER BY accuracy DESC)`. |
| ROW\_NUMBER vs RANK vs DENSE\_RANK? | With ties: ROW\_NUMBER gives different numbers (1, 2, 3); RANK repeats and skips (1, 1, 3); DENSE\_RANK repeats without skipping (1, 1, 2). |
| What is an index? | Like a book's index, it helps the database find rows without scanning the whole table. Reads get faster; writes get a little slower and it uses extra space. |

#### Machine learning

| Question | Simple answer |
| --- | --- |
| Supervised vs unsupervised? | Supervised learning learns from labelled examples, like images with boxes. Unsupervised learning finds patterns without labels, like grouping similar images. My annotation work creates the labels that supervised models learn from. |
| Regression vs classification? | Regression predicts a number, like a price. Classification predicts a category, like car or pedestrian. |
| What is gradient descent? | It improves the model step by step: it finds the direction that reduces the loss and moves the weights a small step that way. The learning rate sets the step size. |
| What is overfitting? | The model memorises the training data and fails on new data: high training accuracy, low validation accuracy. Fixes: more or cleaner data, a simpler model, regularization, early stopping, augmentation. |
| Why train, validation and test sets? | Training data teaches the model, validation data helps choose settings, and test data is used once at the end for an honest score. Tuning on the test set makes the score too optimistic. |
| Precision vs recall? | Precision: of everything the model called a pedestrian, how many were real pedestrians. Recall: of all real pedestrians, how many the model found. In driving, missing a pedestrian is dangerous, so recall matters a lot. |
| What is a confusion matrix? | A table of predicted vs actual classes, showing true and false positives and negatives. It shows which classes get mixed up, like truck and bus. |
| What is ROC-AUC? | The ROC curve shows true-positive rate vs false-positive rate at every threshold; AUC is the area under it. 1.0 is perfect and 0.5 is random guessing. It does not depend on one threshold. |
| What is cross-validation? | Split the data into k parts, train on k−1 and test on the last, and repeat k times. The average score is more reliable than a single split. |
| Bias–variance trade-off? | High bias: the model is too simple and underfits. High variance: it is too complex and overfits. We choose the balance with the best validation score. |
| Random forest vs gradient boosting? | A random forest trains many trees on random samples and averages them, which reduces overfitting. Boosting trains trees one after another, each fixing the last one's errors; it is often more accurate but needs more tuning. |
| How do you handle imbalanced data? | First choose the right metric, like recall or F1, not accuracy. Then use class weights, resampling, more data for the rare class, or a tuned decision threshold. |

#### Deep learning

| Question | Simple answer |
| --- | --- |
| What is a neural network? | Layers of simple units. Each multiplies its inputs by weights, adds a bias and applies an activation function. Stacking layers lets the network learn complex patterns. |
| Why activation functions? | Without them, many layers behave like one straight-line model. Functions like ReLU add non-linearity, so the network can learn curves and shapes. |
| What is backpropagation? | After a prediction, we measure the loss. Backpropagation sends the error backwards to find how much each weight caused it, and gradient descent updates the weights. |
| Epoch, batch, learning rate? | An epoch is one full pass over the training data. A batch is the small group of examples used for one update. The learning rate is the size of each update. |
| What is a CNN? | A CNN slides small learned filters over the image to find edges and textures; deeper layers combine them into object parts. In ECE I studied convolution for signals; a CNN uses the same idea in 2D. |
| What is transfer learning? | Start from a model trained on a big dataset and fine-tune it on a smaller one. It needs less data and time; I did this for my detector. |

#### Computer vision

| Question | Simple answer |
| --- | --- |
| What is IoU? | Intersection over Union: the overlap area of two boxes divided by their combined area. 1 is a perfect match, 0 is no overlap. A detection usually counts as correct above 0.5. |
| What is NMS? | A detector often predicts several boxes for one object. Non-maximum suppression keeps the most confident box and removes others that overlap it heavily. |
| What is mAP? | For each class we compute average precision from the precision-recall curve, then average across classes. mAP50 uses IoU 0.5; mAP50-95 averages thresholds from 0.5 to 0.95, so it rewards tight boxes. |
| Classification vs detection vs segmentation? | Classification says what is in the image. Detection says what and where, with boxes. Segmentation labels every pixel. |
| Camera vs LiDAR? | A camera gives colour and texture, good for signs and traffic lights, but no direct distance. LiDAR gives accurate 3D distance with laser points, but no colour. Self-driving systems combine both. |
| What is tracking? | Detection finds objects in each frame; tracking links them across frames and keeps the same ID for the same object, so the system knows it is the same pedestrian moving. |

#### GenAI and LLM apps

| Question | Simple answer |
| --- | --- |
| What is an LLM? | A model trained on huge amounts of text to predict the next token. Repeating that step produces an answer. It is powerful but can sound confident when it is wrong. |
| Token and context window? | A token is a piece of text, often part of a word. The context window is how many tokens the model can handle at once, including the prompt and the answer. |
| What is temperature? | It controls randomness. Low temperature gives focused, repeatable answers; high temperature gives more varied ones. For evaluation and facts I use a low temperature. |
| What is a hallucination? | A confident but false statement. I reduce it by giving the model the right documents (RAG), asking for citations, allowing "I don't know", and evaluating faithfulness. |
| What is RAG? | Before answering, we search our documents for relevant passages and give them to the LLM with the question. It is like an open-book exam: answers become current and traceable to sources. |
| What is an embedding? | A list of numbers that represents the meaning of text, so similar meanings sit close together. We compare embeddings with cosine similarity to find relevant chunks. |
| How do you choose chunk size? | Too small loses context; too large adds noise and cost. I test 2–3 sizes and keep the one with the best retrieval hit rate on my golden questions. |
| How do you evaluate a RAG app? | I test the two parts separately. Retrieval: did we fetch the right chunks (hit rate, MRR)? Generation: is the answer faithful to those chunks and relevant to the question? I use a golden test set, LLM-as-judge scores and some human review. |
| LLM-as-judge: risks? | It is fast and cheap but can be biased, for example toward longer answers. So I first compare its scores with human ratings, as I did with 30 answers, before I trust it. |
| Fine-tuning vs RAG vs prompting? | Try prompting first, because it is cheapest. Use RAG when the model needs private or changing knowledge. Fine-tune when you need a consistent style or skill that prompting cannot give, and you have good training data. |
| What is tool calling, and what is an agent? | With tool calling, the model asks for a function, like "search documents", and our code runs it and returns the result. An agent repeats this loop, choosing tools step by step until the task is done. |
| What is MCP? | The Model Context Protocol is a standard way to connect tools and data to AI applications. You write a tool server once, and any MCP-compatible client can use it. |
| What is prompt injection? | Text in user input or a document that tries to override the system's instructions, like "ignore previous instructions". Defences: keep instructions separate from data, limit tool permissions, check outputs, and test with attack examples. |

#### Engineering

| Question | Simple answer |
| --- | --- |
| REST API: GET vs POST? | A REST API lets programs talk over HTTP. GET reads data; POST sends data to create or process something, like uploading a label file to `/validate`. |
| Docker image vs container? | Docker packages an app with everything it needs, so it runs the same everywhere. An image is the recipe; a container is a running copy of it. |
| Git merge vs rebase? | Merge joins two branches and keeps both histories with a merge commit. Rebase replays my commits on top of the latest main branch for a straight history. I don't rebase shared branches. |
| Why tests and CI? | Tests catch mistakes early. CI runs them automatically on every push, so a broken change is caught before it is merged. |

**Tamil note:** Interview-la theriyadha question vandha bayappada vendam. "I'm not sure, but I think…"-nu honest-a sollunga; adhu dhaan nalla impression kudukkum.

## 11. Job Application Strategy

Apply in **three waves that match your proof**: bridge roles from Week 3, AI evaluation and junior AI engineer roles from Weeks 11–12, and computer vision / perception roles from Week 18. Keep your current job until you have a written offer.

### Roles, what they ask for, and your gap

| Role and titles to search | What job posts ask for | You have now | You add (week) | Apply from |
| --- | --- | --- | --- | --- |
| **Technical AI trainer / LLM evaluator** (remote contract): "AI Trainer – Python", "Coding Expertise for AI Training" | Python you can read and write, judging LLM output, clear written English. Examples: [Outlier](https://wellfound.com/jobs/3082505-remote-coding-expertise-for-ai-training-india-based-non-us), [Turing](https://work.turing.com/r/8ZxbHe4qSQ), [Mindrift](https://apply.workable.com/toloka-ai/jobs/view/5696B13AF9.md) | LLM evaluation experience, intermediate Python | Python fluency and DSA (Weeks 1–4), Python certificate (Week 4) | Week 3 |
| **AI data quality / data tooling** (annotation and perception data teams) | Python scripts for data validation, SQL, annotation formats | Perception-data domain knowledge | P1 LabelLens (Week 7) | Week 8 |
| **AI evaluation / GenAI QA engineer** | Golden datasets, LLM-as-judge, rubric scoring, Python, pytest (see [this evaluation post](https://careers.hcltech.com/job/Senior-Technical-Lead/1366965155/)) | Human evaluation experience | P2 evaluation suite (Weeks 9–11) | Week 11 |
| **Junior AI engineer / GenAI developer** | Python, LLM APIs, RAG, FastAPI, and at least one GenAI project with LangChain or LangGraph ([entry-level example](https://cdo.business.rice.edu/jobs/tata-consultancy-services-tcs-ai-engineer-21/), [0–2 years example](https://www.jobaaj.com/job/recruitbots-ai-ai-engineer-delhi-delhi-0-to-2-years-2193303)) | Python, FastAPI basics, LangChain start | P2 MVP (Week 11), Docker (Week 12), v1.0 (Week 14) | Week 12 |
| **Perception data / ADAS validation / junior CV engineer** | Python (pandas, NumPy) scripts for test data, precision/recall, mAP, ground truth and edge cases ([perception validation](https://www.teamblind.com/jobs/321786624), [ADAS evaluation](https://wellfound.com/jobs/4635890-adas-evaluation-engineer)) | AV annotation experience, ECE degree | P3 DriveSight (Weeks 15–20) | Week 18 |
| **Junior ML engineer / associate data scientist** (stretch) | ML fundamentals, SQL, pandas, statistics | SQL, Python | ML mini-project (Week 11), P3 | Week 16, selectively |

AI-trainer roles are usually contracts without benefits (one Turing post says no medical or paid leave), so treat them as a bridge, not the goal. Many ADAS validation roles in Chennai are on-site and also ask for automotive tools such as CANoe, CAPL and Python scripting ([example](https://expleo-jobs-in-en.icims.com/jobs/50286/system-vehicle-validation/job)); prefer the ones that focus on Python and data analysis.

### When and how much to apply

| Weeks | Target roles | Applications per week | Proof you can show |
| --- | --- | --- | --- |
| 3–10 | Bridge roles; from Week 8 also data-tooling roles | 3–5 | Your experience, Python and SQL certificates, P1 from Week 7 |
| 11–16 | + AI evaluation and junior AI engineer roles | 5–6 | P2 MVP, then v1.0; ML mini-project |
| 17–20 | + computer vision and perception roles | 8–10 | P3, MCP mini-project |
| 21–24 | All targets, referrals first | 10+ | 3 projects, demos, system designs |

### Where to apply

- **Job sites:** LinkedIn Jobs (filters: past week, entry level, remote or hybrid; an alert for each title), Naukri (0–2 years; keywords "GenAI", "RAG", "LLM evaluation", "computer vision"), Wellfound, Instahyre, Cutshort, Hirist, and company career pages.
- **AI-training platforms** (bridge roles): Outlier, Turing, Mindrift, Mercor. Apply only on their official sites.
- **Automotive tech centres** in Chennai, Bangalore, Pune and Hyderabad for perception and ADAS roles; check career pages of companies that post ADAS data or validation jobs, such as Expleo, Aptiv, Mobileye, Tata Technologies and Mercedes-Benz R&D India.
- **Your network:** ex-colleagues from Innodata and Randstad, ECE seniors working in AI, LinkedIn connections. A referral is worth more than ten cold applications.
- **Inside your current job:** ask your lead whether you may automate a QA report or check with Python, within the data rules. Real work code is the strongest proof you can get.

### How to read a job description

- **Green flags:** 0–2 years; "freshers with projects welcome"; Python plus one of RAG, LLMs, evaluation or computer vision; mentoring or training mentioned.
- **Red flags:** 0–1 years but 10+ frameworks, Kubernetes and a PhD; unpaid "trial projects" longer than a few hours; any fee for training, placement, registration or equipment; vague "AI data work" with WhatsApp-only contact.
- **Rule:** apply when you match about 60% of the must-haves, and say honestly what you are still learning.

### Resume (1 page, ATS-friendly)

**Order:** header (name, phone, email, LinkedIn, GitHub, "Chennai · open to remote or hybrid") → 2-line summary → skills, grouped → 3 projects (2–3 bullets each, with real numbers and links) → experience → education → certificates. No tables or graphics: applicant tracking systems cannot read them.

- **Summary:** "AI data and LLM evaluation specialist with one year on Meta and NVIDIA projects, now building and evaluating AI applications in Python. Projects: a RAG assistant with automated evaluation, an annotation-QA toolkit and a traffic-object detector."
- **Innodata bullet:** "Evaluated LLM responses for accuracy, relevance and guideline compliance on a Meta LLM project; flagged errors and inconsistencies; reviewed prompts for quality." Add numbers (tasks per week, quality score) only if they are true and allowed.
- **Randstad bullet:** "Annotated video and LiDAR-related perception data (obstacles, traffic signs, traffic lights) for an NVIDIA autonomous-driving project, following detailed labelling guidelines and quality checks."
- **Project bullet example:** "Built GuideBot, a RAG assistant over public driving-dataset guidelines (LangChain, Chroma, FastAPI); created a 50-question golden set; measured retrieval hit rate and answer faithfulness (DeepEval); checked the LLM judge against 30 human ratings (Cohen's kappa)."
- **Versions:** v1 in Week 3, v2 in Week 12, v3 in Week 21, final in Week 24.

### GitHub and LinkedIn

- **GitHub:** a profile README (who you are, 3 projects with one-line results, contact); pin LabelLens, GuideBot, DriveSight and ml-practice; every repo follows the README pattern in Section 9 and has tests and a CI badge; commit on at least 4 days a week.
- **LinkedIn headline:** "AI Data & LLM Evaluation | Python · SQL · FastAPI · RAG · Computer Vision | Building measurable AI systems". Put demo videos in Featured, and post a short update when each project ships (Weeks 7, 14 and 20).
- **Your one-line positioning** (use it everywhere): "One year inside real AI projects (LLM evaluation for Meta, perception data for NVIDIA), now building and evaluating AI systems in Python."

**Referral message (send 2 a week from Week 8):**

> "Hi \[name\], I'm \[your name\], an ECE graduate with one year in LLM evaluation and autonomous-driving data annotation. I recently built \[project in one line, with link\]. I saw the \[role\] opening at \[company\], and I think my evaluation background fits. Could you refer me, or tell me who I could talk to? Thank you!"

### Stay safe

- Never pay for a job, a "placement guarantee" or registration.
- Check your contract before naming clients, and never share client data.
- Keep your current job until you have a written offer.

**Tamil note:** Six months mudiya wait panna vendam. Week 3-la irundhe apply pannunga; proof vara vara better roles-ku move aagunga.

## 12. Monthly Milestones

Each month ends on a Sunday with an assessment and a full mock interview. You pass a month when you meet its **gate**; if you miss one item, carry it into the first week of the next month and use the catch-up rules in Section 13.

| Month (ends) | You can build | You can explain | You can answer | Gate (measurable) |
| --- | --- | --- | --- | --- |
| 1 (Sun 10 Jan) | LLM response rater; `POST /rate` API; LabelLens stats, 6 validation rules, conversion, 15+ tests | Self-introduction; your Innodata and NVIDIA work; how an LLM generates text | Python basics to generators and decorators; SQL joins, grouping, window functions; tokens, temperature, hallucination | HackerRank Python (Basic) and SQL (Basic) passed; weekly tests ≥ 70%; 6+ applications sent |
| 2 (Sun 7 Feb) | LabelLens v1.0 (API, agreement metrics, SQLite reports); RAG from scratch; retrieval mini-eval; churn pipeline; GuideBot ingestion | Project 1 in 2 minutes; how RAG works; precision vs recall with a driving example | Regression and classification metrics, overfitting, cross-validation, embeddings, chunking | SQL (Intermediate) passed; P1 tagged v1.0; mock 1 ≥ 12/20; 20+ applications in total |
| 3 (Sun 7 Mar) | GuideBot MVP: golden set, DeepEval results, judge agreement, API, UI, tests, Docker Compose; ML mini-project | How you evaluate a RAG system; how you checked the LLM judge; your churn model and metric choice | Trees, ensembles, bias–variance, regularization, imbalance; RAG design; prompt injection; Docker basics | Problem Solving (Basic) passed; mock 2 ≥ 14/20; applying to AI evaluation and junior AI engineer roles; 37+ applications |
| 4 (Sun 4 Apr) | GuideBot v1.0 with CI, logging and demo; CNN on FashionMNIST; transfer-learning lab; DriveSight dataset QA, baseline and first fine-tune | Project 2 in 3 minutes; a PyTorch training loop; how a CNN works (with your ECE link) | Neural networks, backpropagation, loss and optimizers, transfer learning, IoU, NMS, mAP, fine-tuning vs RAG | P2 v1.0 released with a LinkedIn post; mock 3 ≥ 14/20; 57+ applications |
| 5 (Sun 2 May) | DriveSight v1.0 (experiments, error analysis, label fixes, `/detect` API, pre-labelling); LabelLens MCP server + agent; GuideBot agent mode | Project 3 in 3 minutes; how label errors changed your model; what MCP is | Detection metrics, small objects, tracking, camera vs LiDAR, tool calling, agent evaluation | P3 tagged v1.0; mock 4 ≥ 16/20; applying to CV and perception roles; 91+ applications |
| 6 (Sun 30 May) | Polished portfolio (profile README, 4 pinned repos, demo videos, 1-page PDF); 3 system-design write-ups; 2 take-home simulations | Any project live in 3 minutes; each system design in 30 minutes | The top 40 answer-bank questions without notes; HR questions (salary, notice period, relocation) | Final mocks ≥ 16/20; final written test ≥ 75%; 131+ applications; a weekly job-search routine in place |

**Certificates you will hold by Week 12:** HackerRank Python (Basic), SQL (Basic), SQL (Intermediate), Problem Solving (Basic), plus Kaggle Learn Pandas, Intro to ML and Intermediate ML. They are small signals, but they help a fresher profile pass first screening.

## 13. Progress Tracking

Track **one row per week** with the numbers below, and check the weekly list every Sunday in the planning slot. Two red flags in a row mean you change the plan, not your sleep.

### Weekly checklist (copy it every Sunday)

- [ ] 18 hours done (15 is acceptable in a festival week)
- [ ] All 14 blocks done, or moved to a named slot
- [ ] Weekly assignment passes its "Done when" check (Section 8)
- [ ] DSA problems solved as planned (usually 2–5)
- [ ] SQL problems solved as planned (when scheduled)
- [ ] GitHub commits on at least 4 days
- [ ] Weekly test score ≥ 70%
- [ ] Mock interview done and scored out of 20
- [ ] Friday's 5 questions spoken and recorded
- [ ] Applications sent as planned (Section 11)
- [ ] Learning log updated (3 lines per block)
- [ ] Next week checked and planned

### Measurable criteria

| Measure | Target | Red flag |
| --- | --- | --- |
| Study hours | 18 a week (15 in a festival week) | Under 12 for 2 weeks in a row |
| Weekly test | ≥ 70% every week; ≥ 80% from Month 4 | Under 60% twice in a row |
| Mock interview score (/20) | 12 by Week 8, 14 by Week 12, 16 by Week 20 | No improvement for 3 weeks |
| DSA problems (total) | 20 by Week 8, 45 by Week 16, 85 by Week 24 | Under half the target |
| LeetCode SQL 50 | 25 done by Week 8, all 50 by Week 16 | Under 15 by Week 8 |
| GitHub activity | Commits on 4+ days a week | Fewer than 2 days in a week |
| Project releases | P1 v1.0 Week 7 · P2 v0.9 Week 11, v1.0 Week 14 · P3 v1.0 Week 20 | Any release 2+ weeks late |
| Applications (total) | 6 by Week 4, 20 by Week 8, 37 by Week 12, 57 by Week 16, 91 by Week 20, 131 by Week 24 | No interview calls after 40 applications: fix your resume first |
| Certificates | 4 HackerRank + 3 Kaggle by Week 12 | A failed test not retaken within 3 weeks |

Keep these columns in a simple spreadsheet: week, hours, blocks done, assignment passed, DSA count, SQL count, test %, mock /20, applications, interview calls, notes.

### Catch-up rules

1. **Missed one weekday:** do not double the next day. Move only that day's project or interview block into the next free slot, and drop a revision or DSA block instead.
2. **Missed 2+ days:** drop stretch items first (KITTI LiDAR lab, tracking video, GuideBot agent mode, LinkedIn article). Never drop a project milestone or the Sunday mock.
3. **A whole week behind:** shift the plan by one week and shorten Month 6 polish (Weeks 22–23 have room). Never skip a month-end assessment.
4. **Ahead of plan:** add depth to the current project, not new topics.
5. **No interview calls after 40 applications:** rewrite your resume summary and project bullets, ask 2 seniors to review them, and send more referral requests.

### Month-end review (last Sunday of each month, in the planning slot)

1. What can I build now that I could not build last month?
2. Which weekly tests or mock answers were weakest, and why?
3. Did I meet the month's gate in Section 12?
4. How many applications and interview calls did I get?
5. What will I drop, keep or change next month?

**Tamil note:** Oru week miss aanaa tension aaga vendam. Optional tasks-a vittudunga; aana project milestone-um Sunday mock-um vida koodadhu.
