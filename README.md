<p align="center">
  <a href="https://www.marcosconci.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://www.marcosconci.com/images/readme/banner-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://www.marcosconci.com/images/readme/banner-light.png">
      <img alt="Marcos Conci — Data & Automation Engineer" src="https://www.marcosconci.com/images/readme/banner-light.png" width="1200">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://marcosconci.com">Website</a> ·
  <a href="https://linkedin.com/in/marcosconci/">LinkedIn</a> ·
  <a href="mailto:marcosconci@gmail.com">Email</a>
</p>

<p align="center">I build software, automate things, and write about what I learn.</p>

## At a glance

* **Education:** Bachelor's degree in Computer Science in progress at Unochapecó.
* **Interests:** Software architecture, artificial intelligence, and distributed systems.
* **Currently exploring:** Agentic systems and developer tooling.

## Featured Projects

### [Social Selling Pipeline](https://github.com/marcosconci1/social-selling-pipeline)

`Python` `SQL` `Databricks` `PySpark` `Delta Lake` `OpenAI` `Google Sheets API`

*Production case study*  
A production data pipeline that processes thousands of LinkedIn posts, identifies relevant content, generates contextual responses, and delivers them for human review.

**An estimated 20 to 40 hours of manual triage saved monthly**, replacing one to two hours of daily post screening for the growth team.

```mermaid
---
config:
  look: classic
  htmlLabels: false
  themeVariables:
    fontSize: 18px
  flowchart:
    wrappingWidth: 300
    rankSpacing: 10
    nodeSpacing: 12
    padding: 3
    curve: linear
---
flowchart TD
    A[Ingest → Clean → Enrich] --> B[Relevance filter]
    B --> C[Generate comments]
    B -.-> X[Drop irrelevant posts]
    C --> D[Google Sheets · Human review]
    D --> E[Approved: post manually]
    D -.-> Y[Rejected: discard]
    classDef default fill:transparent,stroke:#89939e,stroke-width:1px,filter:none
    linkStyle default stroke:#89939e,stroke-width:1px
```

[Architecture and reliability patterns](https://github.com/marcosconci1/social-selling-pipeline/blob/main/docs/wiki/Architecture.md)

### [CLI Router](https://github.com/marcosconci1/cli-router)

`Python` `Linux` `AI Orchestration` `MIT License`

*Open source*  
A Hermes Agent plugin that distributes coding tasks across AI coding tools based on available quota and model performance, with isolated execution and independent code reviews.

```mermaid
---
config:
  look: classic
  htmlLabels: false
  themeVariables:
    fontSize: 18px
  flowchart:
    wrappingWidth: 300
    rankSpacing: 10
    nodeSpacing: 12
    padding: 3
    curve: linear
---
flowchart TD
    A[Select CLI] --> B[Isolated run and commit]
    B --> C[Independent reviews<br/>by default]
    C --> D[Both pass: done]
    B -. Quota or check fails .-> H[Managed ai-memory<br/>handoff?]
    C -. Fail .-> H
    H -->|Confirmed| A
    H -.-> S[Else stop and keep work]
    classDef default fill:transparent,stroke:#89939e,stroke-width:1px,filter:none
    linkStyle default stroke:#89939e,stroke-width:1px
```

[How it works](https://github.com/marcosconci1/cli-router#how-it-works)

## Selected Projects

**[Library Query](https://github.com/marcosconci1/library-query):** Semantic search across document libraries with precise source references.  
`Python` `Qdrant` `Docker`

**[Question Bank](https://github.com/marcosconci1/question-bank):** Local extraction, validation, indexing, and retrieval of exam questions with source provenance.  
`Python` `MCP` `Information Retrieval`

**[Julia Mandelbrot](https://github.com/marcosconci1/julia-mandelbrot):** Classifies daily financial price series by trend and volatility, estimates regime transition probabilities, and produces a terminal report.  
`Python` `NumPy` `pandas` `Time Series`

## Tools & Technologies

**Languages:** Python, SQL, JavaScript  
**Data:** Databricks, Apache Spark, Delta Lake, Qdrant  
**Infrastructure:** Docker, Git, GitHub Actions, Bash  
**Linux:** Arch Linux, Omarchy, Hyprland  
**AI & Automation:** Hermes Agent, Claude Code, Codex, MCP

## Previously at

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/baires-dark.svg"><img src="assets/baires.svg" alt="BairesDev" width="102"></picture>
  &nbsp; · &nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/scale-dark.svg"><img src="assets/scale.svg" alt="Scale AI" width="76"></picture>
  &nbsp; · &nbsp;
  <img src="assets/prevision.svg" alt="" width="16"> Prevision
</p>
