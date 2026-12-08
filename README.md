<h1 align="center">Jasmin (Mingqin) Yu</h1>

<p align="center">
  <sub>AI Engineer and Data Scientist, Sydney. I build LLM systems, agents and data pipelines where every number traces to its source and every model is measured before it is trusted.</sub>
</p>

<p align="center">
  <a href="https://inspiring-ming.github.io/Ming-sGalaxyWorld/"><img src="https://img.shields.io/badge/Website-6c63ff?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="https://inspiring-ming.github.io/portfolio/"><img src="https://img.shields.io/badge/Design_Notes-1a1a1a?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/mingqin-yu/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://scholar.google.com/citations?user=1nRQ9twAAAAJ&hl=en"><img src="https://img.shields.io/badge/Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white"></a>
  <a href="mailto:mingchin.yuyu@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

<p align="center">
  <b>Data engineering → knowledge graphs → LLM extraction and agents → governance → trustworthy answers.</b><br>
  The <a href="https://inspiring-ming.github.io/portfolio/">design notes</a> give one page per project: the problem, the options weighed, the choice made and where it sits in the code.
</p>

<table>
<tr>
<td width="50%" valign="top">

### 🤖 Reporting Agent · agentic AI, RAG

One question, two paths over 937,000 metric rows: a fixed retrieval pipeline and a five-tool agent under an eight-turn cap. Each answer labels what the store evidenced and what the model added, and a figure the data does not support is withheld. The fixed path stayed the default: cheaper, easier to test, same answer for most questions.

**[Design notes](https://inspiring-ming.github.io/portfolio/reporting-agent.html)** · [Code](https://github.com/Inspiring-Ming/Reporting-Agent-for-ESG) · [Demo page](https://inspiring-ming.github.io/Reporting-Agent-for-ESG/)
<br>`Python` `Anthropic API` `SQLite` `Flask` `Docker` `21 tests in CI`

</td>
<td width="50%" valign="top">

### 🧭 Portfolio Agent · AI governance

The controls a bank needs before an agent touches its data. Three MCP servers behind one FastAPI gateway; a signed session token carries the caller's role; a trade that breaches a mandate limit waits for a second approver; a number check rejects any draft with a figure that came from neither the request nor a tool result. It caught invented figures in 4 of 21 drafts. Probes with forged tokens and wrong-role approvals were all blocked.

**[Design notes](https://inspiring-ming.github.io/portfolio/portfolio-agent.html)** · [Code](https://github.com/Inspiring-Ming/AI-Agent-for-ESG) · [Demo page](https://inspiring-ming.github.io/AI-Agent-for-ESG/)
<br>`Claude` `MCP` `FastAPI` `Docker Compose` `pytest`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🕸️ OntoMetric · LLM information extraction

Free-form extraction from long reporting standards looked right and often was not. Defining each metric in an ontology and letting the model fill that schema took accuracy from under 10% to 65 to 90%, cut cost per validated result 48 times, and left every entity with its source page. IEEE ICKG 2026.

**[Design notes](https://inspiring-ming.github.io/portfolio/ontometric.html)** · [Code](https://github.com/Inspiring-Ming/OntoMetric) · [Paper](https://arxiv.org/abs/2512.01289)
<br>`Ontology-guided prompting` `Schema validation` `Provenance` `LLM evaluation`

</td>
<td width="50%" valign="top">

### 🧱 Metric Knowledge Graph System · data engineering

One shared set of 100+ metric definitions in RDF, 420,000+ records loaded under a data contract, a REST API, and reports an auditor can follow back to the source row. The PhD system; the industry partner's analysts tested it. IEEE ICWS 2026.

**[Design notes](https://inspiring-ming.github.io/portfolio/esg-metric-system.html)** · [Code](https://github.com/Inspiring-Ming/ESG-Metric-KG-System) · [Paper](https://doi.org/10.1109/ICWS72778.2026.00052)
<br>`RDF / SPARQL` `Data contracts` `Flask REST API` `Data lineage`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📰 NewsImpact · MLOps, statistics

An hourly pipeline that asks two questions of every news story: is it real, and did the stock move more than its market? Event study against SPY and STW, Bayesian source reliability, a spend-capped model gateway, modules that talk only through typed events, 151 tests and 37 decision records in CI.

**[Design notes](https://inspiring-ming.github.io/portfolio/newsimpact.html)** · [Code](https://github.com/Inspiring-Ming/NewsImpact)
<br>`Python` `Event study` `Bayesian inference` `GitHub Actions` `Docker`

</td>
<td width="50%" valign="top">

### 📊 Company Metrics Explorer · data science

6.6M raw observations cleaned into a matrix of 57,771 companies by 95 metrics, then PCA and K-Means to see what separates companies. The leading factor measured how much a company reports, not how it performs, and was flagged as a data artefact before anything was built on it. Served with a read-only SQL console.

**[Design notes](https://inspiring-ming.github.io/portfolio/esg-landscape.html)** · [Dashboard](https://huggingface.co/spaces/Inspiring-Ming/esg-landscape-explorer) · [Code](https://github.com/Inspiring-Ming/DataAnalysis_SQL-ML)
<br>`pandas` `scikit-learn` `SQLite` `Streamlit`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚖️ LLM-as-a-judge study · evaluation

Two models scored the same 20 bank reports against a reporting standard and disagreed on the gap (0.172 vs 0.464). So the score itself went under test: weight and prompt ablations, three-run stability, and 30 human-checked pairs. Technological Forecasting and Social Change, accepted.

**[Design notes](https://inspiring-ming.github.io/portfolio/materiality-study.html)** · [Code](https://github.com/Inspiring-Ming/Quantifying-Materiality-Misalignment-Risk-) · [Results](https://inspiring-ming.github.io/Quantifying-Materiality-Misalignment-Risk-/)
<br>`LLM-as-a-judge` `Ablations` `Reproducibility` `Human validation`

</td>
<td width="50%" valign="top">

### 🎬 IMDb sentiment · deep learning

The standard Keras tutorial flattens the embedding layer and discards word order. Three architectures on identical splits, Word2Vec trained on the training split only: average pooling won (0.838 accuracy, 0.840 F1) over both the tutorial and an LSTM.

**[Design notes](https://inspiring-ming.github.io/portfolio/imdb-sentiment.html)** · [Code](https://github.com/Inspiring-Ming/imdb-sentiment-dl)
<br>`TensorFlow / Keras` `Word2Vec` `Leakage-free splits` `Docker`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🛠 Toolkit

`Python` `SQL` `pandas` `scikit-learn` `TensorFlow` `Statistics` `Bayesian inference`

`Anthropic API` `OpenAI API` `Agentic AI` `MCP` `RAG` `Knowledge graphs` `LLM evaluation` `Guardrails`

`FastAPI` `Flask` `Docker` `GitHub Actions` `pytest` `Streamlit`

PhD in Computer Science and Engineering, UNSW (2026): LLM and knowledge-graph systems that give traceable answers from long documents, on an industry programme with Cognitivo and Westpac. Two years in corporate banking before that. Teaching and research associate at UNSW and the University of Sydney since 2023.

**Published:** [TFSC 2026](https://scholar.google.com/citations?user=1nRQ9twAAAAJ&hl=en) · [IEEE ICWS 2026](https://doi.org/10.1109/ICWS72778.2026.00052) · HICSS-59 · [IEEE ICKG 2026](https://arxiv.org/abs/2512.01289) · [*Electronics* 2024](https://doi.org/10.3390/electronics13091719)

</td>
</tr>
</table>
