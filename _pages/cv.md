---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download resume (PDF)]({{ base_path }}/files/main.pdf){: .btn .btn--primary}

Summary
======
Full-stack software engineer (1.5+ years) building web, backend, and LLM infrastructure for an AI financial research platform; NYU M.S. in Computer Science.

Work experience
======
* **May 2025 – Present: Full-Stack Software Engineer, [Terminal X](https://terminal-x.ai)** – AI research platform for financial institutions, New York City
  * Led a 4-engineer rewrite of the company's web app (Next.js, React, gRPC) and moved every user onto it in one cutover with no rollback needed; it serves enterprise clients on their own branded, SSO-enabled sites
  * Built the offline installer, local-LLM routing, egress monitoring, and per-client manifests that enable air-gapped on-prem deployments of the platform
  * Replaced LangChain with native provider SDKs and a multi-provider fallback layer, and built per-call LLM cost tracking by model, deployment, and client; reported spend now matches provider bills within 1%
  * Built the LLM evaluation platform behind [VaR](https://terminal-x.ai/blog/introducing-var), the company's published finance LLM benchmark (22 models, 259 graded runs), replacing a spreadsheet process for picking which model runs each pipeline step
  * Led the cleanup that made the production MySQL database nearly 7x smaller, moving caches and rarely-read data to S3 and dropping unused legacy tables
  * Cut compute cost ~85% for background workloads (evals, cleanup jobs) by moving them off GCP to Hetzner workers deployed with Argo CD
  * Improved Temporal workflow reliability with a timeout hierarchy, cancellation that propagates to running activities, compression for oversized payloads, and queue-jam alerts
  * Built ingestion pipelines for 10+ financial data sources (SEC filings, earnings calls, market and real-estate data) with data-freshness monitoring across all of them

* **Jun 2024 – Aug 2024: Product Management Intern**, Baidu – Beijing
  * Designed and monitored the production integration of an LLM-powered natural-language-to-SQL BI product with Baidu's AppBuilder LLM platform, coordinating API contracts and rollout with engineering and data teams

Skills
======
* **Programming Languages:** Java, Python, C, C++, OCaml, JavaScript, TypeScript, Go, SQL, LaTeX
* **Tools:** React, Next.js, Node.js, gRPC, Prisma, Temporal, MySQL, AWS, GCP, Kubernetes, Terraform, Argo CD, vLLM, Grafana, PyTorch, Flask, JUnit
* **Specialized Skills:** Distributed Systems, LLM Infrastructure & Evaluation, Machine Learning, NLP, Compiler Design, Formal Methods (Coq, Lean; coursework)

Education
======
* **M.S. in Computer Science**, New York University, Courant Institute of Mathematical Sciences (Sep 2023 – May 2025), GPA: 3.632/4.0
  * Coursework: Machine Learning, NLP, Distributed Systems, Operating Systems, Compilers, Algorithms
* **B.S. in Computer Science & Mathematics**, Rutgers University (Sep 2019 – May 2023), GPA: 3.727/4.0
  * Minor in Linguistics, graduated with great distinction

Projects
======
* **Transit-Driven Retail Vacancy Prediction** (2024)
  * AI model predicting NYC retail vacancies using transit and crime data in Python & RapidMiner
  * Achieved prediction accuracy within a margin of fewer than 12 stores per area

* **MiniOO** (github.com/v0lv0/minioo.git) (2023)
  * Object-oriented language interpreter in OCaml: Menhir/ocamllex parser, small-step operational semantics, and a static type checker

* **BMRSs for Phonological Analysis** (github.com/rucll/bmrs) (2021 – 2023)
  * BMRS-based transducer in Python to model phonological transformations
  * Presented at the **Annual Meeting on Phonology 2022, UCLA**

Teaching
======
* **Sep 2023 – May 2025: Data Structures Course Assistant**, New York University – New York City, NY
  * Developed unit testing tools using JUnit in Java and shell, used to grade 800+ students' assignments per semester
  * Independently led recitations and office hours for 60+ students per semester, with 100% positive feedback

* **Sep 2020 – May 2023: Intro to CS Head TA**, Rutgers University – New Brunswick, NJ
  * Designed all recitation materials for a 1000+ student intro CS course in Java and led weekly sections
  * Trained and managed 30+ section leaders per semester, fostering consistent and effective teaching among all sections

Achievements
======
* 2nd place, 2020 Princeton Micro-mouse Competition (East Coast) — Rutgers IEEE Robotics Team
* Built autonomous vehicle for IGVC; trained obstacle detection models in ROS — Rutgers IEEE
