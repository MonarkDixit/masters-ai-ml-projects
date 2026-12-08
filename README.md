# Master's AI/ML Projects

Projects from my Master's in Applied Machine Learning at the University of Maryland, College Park (graduating May 2027). They range from classic machine learning to reinforcement learning, MLOps, and algorithms built from scratch.

Larger projects live in their own repositories and are linked below. Smaller ones are stored in this repository.

---

## At a glance

| Project | What it does | Area | Course | Term |
|---|---|---|---|---|
| [Safe and Offline RL for Insulin Dosing](#safe-and-offline-rl-for-insulin-dosing) | Tests whether RL agents can dose insulin for Type 1 diabetes without being told about meals | Reinforcement learning, healthcare | MSML 635, team of 3 | Fall 2026 |
| [CarbonWatch](#carbonwatch) | MLOps pipeline that monitors carbon-intensity data for drift and signals retraining | MLOps | MSML 605, group project | Spring 2026 |
| [SkillPath](#skillpath) | Turns a target job into an ordered learning roadmap using graph algorithms | Algorithms, graphs | MSML 606, individual | Spring 2026 |
| [NLPrint](#nlprint) | Flags suspiciously similar Amazon reviews with MinHash | Algorithms, hashing, NLP | MSML 606, individual | Spring 2026 |
| [Forest Cover Type Prediction](#forest-cover-type-prediction) | Classifies forest cover from terrain data | Classic ML | Semester 1 | Fall 2025 |
| [Bridging Classic and Modern English](#bridging-classic-and-modern-english) | Translates archaic English and builds a literary chatbot | NLP, LLMs | Research paper | |

---

## Safe and Offline RL for Insulin Dosing

**Repository:** [MonarkDixit/insulin-safe-rl](https://github.com/MonarkDixit/insulin-safe-rl) · **Report:** [final_report.pdf](https://github.com/MonarkDixit/insulin-safe-rl/blob/main/final_report.pdf)

Can a reinforcement learning agent dose insulin better than a standard controller, without causing more low blood sugar, when it is never told when meals happen?

![One test day: basal-bolus, PID and the PPO agent dosing the same patient](assets/insulin-rl/demo_day.png)

- Built a constrained RL setup on the FDA-accepted UVA/Padova simulator (simglucose): 30 virtual patients, trained on adults and tested on teens and children the agents never saw.
- Compared reward design (PPO), a fixed penalty against a learned Lagrangian safety constraint, and offline RL (BC, TD3+BC, CQL), all against a PID controller with the same information, on 600 held-out days with patient-level confidence intervals and paired tests.
- The best agent, PPO with a clinical risk-index reward, met both clinical targets on adults (82.2% time in range, 3.6% below 70 mg/dL). No learned method beat PID (87.6%).
- Traced each shortfall to a concrete cause: a lopsided action mapping, errors that compound over a day in offline RL, and safety constraints that can be met by under-dosing.
- All 35 trained models and a one-command reproduction script are in the repository.

**My role:** designed the environment (observation, action mapping, rewards, safety cost, termination), set up the baselines and tuned PID, built the parallel, seeded PPO training pipeline, and ran the reward study.

**Tech:** Python, Gymnasium, Stable-Baselines3, PyTorch, d3rlpy, OmniSafe, Weights & Biases

<details>
<summary>System architecture</summary>

![System architecture](assets/insulin-rl/architecture.png)

</details>

---

## CarbonWatch

**Repository:** [AmeyHengle/MSML605](https://github.com/AmeyHengle/MSML605) (team repository) · [my fork](https://github.com/MonarkDixit/Fault-Tolerant-MLOps-Pipeline)

An end-to-end MLOps demo for carbon-intensity monitoring.

- FastAPI backend that streams a drift simulation to a dashboard (PCA projection, distribution shift, KS and PSI history, retrain triggers and model versions).
- A batch agent that pulls a live data window, computes drift metrics and writes an HTML drift report with an LLM-generated summary.
- CI/CD with GitHub Actions: deployment, smoke tests, rollback protection and Slack notifications; Docker and load testing with Locust.

**Tech:** Python, FastAPI, scikit-learn, Docker, GitHub Actions, Render, Locust

---

## SkillPath

**Repository:** [MonarkDixit/skillpath](https://github.com/MonarkDixit/skillpath)

Job postings list required skills in a flat list, but skills have a hidden order. SkillPath takes a target role and the skills you already have, and returns a numbered roadmap of what to learn next.

- Models skills as a directed acyclic graph of prerequisites.
- BFS finds how far each missing skill is from what you already know; Kahn's topological sort orders them so every prerequisite comes first.
- DFS cycle detection keeps the graph valid. All graph algorithms are written from scratch, with no graph libraries.
- Streamlit front end, unit tests and a demo video.

**Tech:** Python, Streamlit, pytest

---

## NLPrint

**Repository:** [MonarkDixit/nlprint](https://github.com/MonarkDixit/nlprint)

Detects copy-pasted and suspiciously similar Amazon reviews, treating authenticity as a similarity-search problem.

- Preprocesses reviews into character shingles, then builds feature hashes with a universal hash function written from scratch.
- MinHash signatures (k = 100) estimate Jaccard similarity without comparing texts pair by pair.
- Searches 10,000+ indexed reviews in under 100 ms; a custom FNV-1a hash keeps signatures stable across runs.
- Streamlit front end and a demo video.

**Tech:** Python, Streamlit, Hugging Face Datasets

---

## Forest Cover Type Prediction

**Folder:** [forest-cover-prediction](forest-cover-prediction)

An end-to-end pipeline that classifies 7 forest cover types from 55 cartographic features (UCI Covertype dataset).

- Exploratory analysis, log transforms for skewed features, scaling and PCA experiments.
- Compared Random Forest, Extra Trees, histogram gradient boosting and logistic regression.
- About 95% test accuracy with Random Forest; elevation was the strongest predictor.

**Tech:** Python, pandas, scikit-learn, Matplotlib, Seaborn

---

## Bridging Classic and Modern English

**Folder:** [research-paper-classic-modern-english-nlp](research-paper-classic-modern-english-nlp)

A research paper on making classical English literature more accessible with NLP.

- Fine-tuned T5 to translate archaic text into modern English, which outperformed BERT on BLEU.
- Fine-tuned LLaMA-3 as a literary chatbot that answers as a character (BLEU about 0.6 on a custom Merchant of Venice dataset).
- spaCy named-entity recognition to explain characters, places and historical references.

**Tech:** Python, Hugging Face Transformers, T5, LLaMA-3, spaCy

---

## Skills

| Area | Tools and methods |
|---|---|
| Reinforcement learning | PPO, constrained RL (Lagrangian), offline RL (BC, TD3+BC, CQL), Gymnasium, Stable-Baselines3, d3rlpy |
| Machine learning | scikit-learn, PyTorch, tree ensembles, statistical evaluation (confidence intervals, paired tests) |
| NLP | Transformers, T5, LLaMA-3, spaCy, MinHash and feature hashing |
| MLOps | FastAPI, Docker, GitHub Actions, drift detection, experiment tracking (Weights & Biases) |
| Algorithms | Graph algorithms (BFS, DFS, topological sort), hashing, built from scratch |

---

## Author

**Monark Dixit**
Master's student in Applied Machine Learning, University of Maryland, College Park
