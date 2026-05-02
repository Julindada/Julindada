# Hi, I'm Frank 👋

Backend software engineer based in **Berlin, Germany**. I focus on Java backend development and have been building AI-driven agentic systems with LangGraph.

---

## 🛠 Tech Stack

**Primary:** Java · Spring Boot · MyBatis · MySQL  
**Also use:** Python · LangGraph · Vue.js · Android  
**Tools:** Maven · Gradle · Git · Linux

---

## 🌟 Featured Project — Chorus 心声合唱

> *A psychology-driven multi-agent decision support system* · Active development · 2026

Chorus is built on **LangGraph** and models the internal conflict that happens in the human mind when making a difficult decision. Instead of giving external advice, it simulates 7 parallel psychological agents — each grounded in a different branch of psychology — that argue, negotiate, and converge toward a consensus decision report.

**The 7 agents:**

| Agent                   | Psychological Basis                 | Role                                                         |
| ----------------------- | ----------------------------------- | ------------------------------------------------------------ |
| Arbiter (逻辑法官)      | System 2 / Prefrontal cortex        | Cost-benefit analysis, probability judgment                  |
| Empath (情绪侦探)       | System 1 / Appraisal theory         | Surfaces hidden emotional signals, detects fear vs. excitement |
| Soothsayer (躯体预言家) | Somatic marker hypothesis (Damasio) | Predicts impact on stress, energy, and sleep                 |
| Compass (意义向导)      | Logotherapy (Frankl)                | Evaluates alignment with long-term goals and life narrative  |
| Narrator (自我叙述者)   | Narrative identity theory (McAdams) | Detects conflicts with self-image                            |
| Conscience (良知证人)   | Schwartz value theory               | Surfaces the gap between the decision and personal values — no judgment |
| Guardian (关系守护者)   | Attachment theory                   | Assesses impact on family, partner, and close social circle  |

**How it works:**

```
intake → classify decision type → detect cognitive biases → reality check (web search)
  → 7 agents evaluate in parallel → entropy monitoring
    → (if high disagreement) debate loop → consensus → final report
```

When the agents disagree significantly, an entropy monitor routes them into a debate loop until divergence drops below the threshold. The user's Schwartz value profile is persisted in a local SQLite database and loaded automatically on subsequent runs.

`Python` · `LangGraph` · `Multi-Agent` · `LLM (Qwen)` · `SQLite` · `Tavily`

---

## 🚀 Other Projects

### [apply_job](https://github.com/Julindada/apply_job)

An AI-powered job hunting pipeline built with **LangGraph**. Scrapes LinkedIn listings via Apify, filters them with rules (deduplication, language detection, keyword exclusion), scores each listing with an LLM, and supports human-in-the-loop review for borderline cases. Results are written to CSV.

`Python` · `LangGraph` · `LLM` · `Apify`

---

### [zeus](https://github.com/Julindada/zeus)

Backend web service for **Celitea**, a student club project at university. Built with Spring Boot 2.2, MyBatis, and MySQL. Packaged as a runnable JAR with shell-based deployment and JDWP remote debugging enabled.

`Java` · `Spring Boot` · `MyBatis` · `MySQL`

---

### [TopKRateOfURL](https://github.com/Julindada/TopKRateOfURL)

Solves a classic big-data problem: find the **top-100 most frequent URLs** in a 100 GB file using only 1 GB of RAM. Shards the file by hash, counts frequencies per shard, then merges using a min-heap.

`Java` · `Algorithms` · `Big Data`

---

### [SearchCourse](https://github.com/Julindada/SearchCourse)

A course search system for university elective selection. Java web application backed by a relational database.

`Java` · `Web` · `Database`

---

### [DangerMonitor](https://github.com/Julindada/DangerMonitor)

Android app for monitoring hazardous sources (危险源监测).

`Android` · `Java` · `Gradle`

---

### [SmartSunshadeProject](https://github.com/Julindada/SmartSunshadeProject)

Android-based smart sunshade control project.

`Android` · `IoT`

---

### [Julindada.github.io](https://github.com/Julindada/Julindada.github.io)

Personal technical blog, hosted via GitHub Pages.

---

### [initrc](https://github.com/Julindada/initrc)

Personal Linux dotfiles and shell configuration.

`Linux` · `Shell`

---

## 📬 Contact

- GitHub: [@Julindada](https://github.com/Julindada)
- Email: frankzhu233@gmail.com
- Location: Berlin, Germany
