<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fraunces&size=26&duration=3000&pause=1200&color=C9A961&center=true&vCenter=true&width=700&lines=AI+Product+Manager+%C2%B7+AI+Engineer;Eight+years+scoping+ambiguity+into+delivery.;Now+I+build+the+systems+myself." alt="Typing SVG" />

</div>

<br>

<table>
<tr>
<td width="72%" valign="top">

### The bridge, not the pivot.

Most people building AI products right now come from one of two directions: engineers who learned to ship, or product people who learned to prompt. I spent eight years doing the harder, slower version of the second thing first — as a business analyst and Scaled Agile product owner inside organizations where a bad requirement doesn't just mean a bad sprint, it means a broken payment rail or a stalled stock-exchange migration.

I ran discovery and delivery for a card-issuing platform used across the Nordic region, a data migration for one of the largest U.S. brokerages, and a systems integration for an Australian government department — learning, project after project, how to turn a stakeholder's vague, half-formed ask into something a team could actually build and measure.

Now I'm doing the same work one layer down the stack. As a Data Science graduate student at the University of North Texas, I design and build the AI systems myself — the routing logic, the evaluation harness, the failure-mode analysis — rather than writing the requirements and handing them to someone else. **The scoping instinct is the same skill. I've just moved closer to the code.**

**📫 Portfolio:** [kanishksharma.dev](https://your-portfolio-url-here) · **💼 LinkedIn:** [linkedin.com/in/kanishksharma1](https://www.linkedin.com/in/kanishksharma1/) · **📍** Denton, TX

</td>
<td width="28%" valign="top" align="center">
<img src="./assets/profile-photo.jpg" width="230" style="border-radius:6px;" alt="Kanishk Sharma"/>
<br><br>

<img src="https://img.shields.io/badge/8-years%20scoping%20%26%20delivering-0d1117?style=flat-square&labelColor=3d6b52&color=0d1117" /><br>
<img src="https://img.shields.io/badge/2-AI%20systems%20shipped%20end--to--end-0d1117?style=flat-square&labelColor=c9a961&color=0d1117" />

</td>
</tr>
</table>

<br>

## 🛠 Two systems, two kinds of ambiguity

One started as a business problem from a client who could describe the pain but not the solution. The other started as a research problem with no shipped precedent. Both needed the same thing first: a scope.

<br>

<table>
<tr>
<td width="50%" valign="top">

### 🔗 [PARTMATIQ](https://github.com/Kan40-ai/PARTMATIQ)
**Business Problem → Agentic Platform**

Intelligent loan participation, powered by an agentic co-pilot. Match counterparties, box loan tapes, and benchmark against peers — through natural language.

Solo AI engineer & product owner, commissioned by a mid-size ALM advisory firm in Texas. Delivered through weekly agile cycles with client feedback, translating "build us an AI assistant" into a working **18-type query taxonomy** across two core workflows — the actual engineering spec.

Four-layer routing pipeline (greeting intercept → priority rules → persona-conditioned LLM classifier → six dispatched routes) so the model only speaks when nothing upstream already knows the answer. Semantic column-mapping fallback (`all-mpnet-base-v2` + cosine similarity) handles loan tapes with non-standard headers.

Tracked 45 defects across 4 routes against a per-route "demo ready" gate — 3 routes shipped on schedule; Document QA was correctly held back rather than demoed broken.

`Python` `LLM Routing` `Sentence-Transformers` `Groq` `Agentic Design`

</td>
<td width="50%" valign="top">

### 🔗 [EthosAI](https://github.com/Kan40-ai/AI_Tutor_v1.1#ethosai)
**Research Problem → Trust-Enforcing Tutor**

A culturally responsive, agentic AI tutor that enforces trustworthiness structurally — not as a post-generation filter. Co-developed as a research project; findings written up as a submitted technical paper.

Scoped "trustworthy" into **six independently measurable dimensions** (Factual Accuracy, Transparency, Pedagogical Alignment, Bias & Fairness, Safety & Ethics, Age-Appropriateness), each its own verification agent, aggregated by a severity cascade (BLOCK / WARN / LOG / PASS) rather than a vote.

Hybrid dense + sparse retrieval (`all-MiniLM-L6-v2` + BM25, reciprocal rank fusion) reranked with a `bge-reranker-v2-m3` cross-encoder. Built **EduTrust-Eval**, extending RAGAS/TruLens-style metrics with education-specific trust dimensions.

**Result:** 120% improvement over an ungrounded LLM baseline, 18.5% over RAG-only (p=0.0008, p=0.0117) — RAG alone barely moved trust; the enforcement layer is what mattered.

`Python` `RAG` `Multi-Agent Systems` `LLM-as-Judge` `Pinecone`

</td>
</tr>
</table>

<br>

## 🧰 The stack on both sides of the bridge

<table>
<tr>
<td valign="top" width="25%">

**AI, ML & NLP**
- Deep Learning — ANNs, CNNs, LSTMs, Transformers
- NLP — BERT, LLMs, RAG, semantic embeddings
- Agentic system design & LLM routing
- Hybrid retrieval — dense + BM25, RRF
- Cross-encoder reranking, LLM-as-Judge

</td>
<td valign="top" width="25%">

**Data & Statistics**
- Feature engineering, EDA, normalization
- Hypothesis testing, A/B testing, ANOVA
- Pandas, NumPy, Plotly, Seaborn
- scikit-learn, cosine similarity
- Python, SQL

</td>
<td valign="top" width="25%">

**Product & Delivery**
- Requirements scoping from ambiguous briefs
- SAFe 5 Agilist, release-train facilitation
- Stakeholder management, weekly iterative delivery
- Evaluation-framework design & defect gating
- Statistical significance testing on eval results

</td>
<td valign="top" width="25%">

**Infrastructure & Web**
- MLflow, Pinecone, TimescaleDB
- Flask, Streamlit
- Groq API, Model Context Protocol (MCP)
- Azure, AWS (working proficiency)
- Power BI, JIRA, Pega

</td>
</tr>
</table>

<div align="center">

<br>

![Python](https://img.shields.io/badge/-Python-0d1117?style=for-the-badge&logo=python&logoColor=C9A961)
![PyTorch](https://img.shields.io/badge/-PyTorch-0d1117?style=for-the-badge&logo=pytorch&logoColor=C9A961)
![TensorFlow](https://img.shields.io/badge/-TensorFlow-0d1117?style=for-the-badge&logo=tensorflow&logoColor=C9A961)
![HuggingFace](https://img.shields.io/badge/-🤗%20Hugging%20Face-0d1117?style=for-the-badge&logoColor=C9A961)
![LangChain](https://img.shields.io/badge/-LangChain-0d1117?style=for-the-badge&logoColor=C9A961)
![SQL](https://img.shields.io/badge/-SQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=C9A961)
![Azure](https://img.shields.io/badge/-Azure-0d1117?style=for-the-badge&logo=microsoftazure&logoColor=C9A961)
![AWS](https://img.shields.io/badge/-AWS-0d1117?style=for-the-badge&logo=amazonaws&logoColor=C9A961)

</div>

<br>

## 📍 Eight years, four countries, one habit: ship what you can measure

```text
2026 — Present   Research Assistant, ML & Intelligent Health Systems — DVXR Lab & PRISM Lab, UNT
2024 — 2025      Senior Consultant 2, Transformation Delivery — Ernst & Young GDS
2021 — 2024      Senior Executive, Program & Project Management — L&T Infotech (Mindtree)
2019 — 2020      Senior Associate, Technology Delivery — PwC Australia
2014 — 2019      Business Development, Sales & Analytics roles — India
```

<br>

<div align="center">

### 📊 GitHub Stats

<img src="https://github-readme-stats.vercel.app/api?username=Kan40-ai&show_icons=true&theme=dark&hide_border=true&bg_color=0d1117&title_color=c9a961&icon_color=5c8a6f&text_color=c7c3b8" height="165"/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=Kan40-ai&theme=dark&hide_border=true&background=0d1117&ring=c9a961&fire=c9a961&currStreakLabel=c9a961" height="165"/>

<br><br>

**I don't see "AI Product Manager" and "AI Engineer" as two different career tracks.**
**I see them as two ends of the same sentence: someone has to know what to build, and someone has to know it actually works.**

<br>

📄 [Full case studies & write-ups →](https://your-portfolio-url-here) &nbsp;·&nbsp; 📧 sharmakanishk891@gmail.com

</div>
