<h1 align="center">Jasmin (Mingqin) Yu</h1>

<p align="center">
  <sub>AI engineer and data scientist, Sydney. I build data and AI systems where every number can be traced to its source and every model is measured before it is trusted.</sub>
</p>

<p align="center">
  <a href="https://inspiring-ming.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-1a1a1a?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/mingqin-yu/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://scholar.google.com/citations?user=1nRQ9twAAAAJ&hl=en"><img src="https://img.shields.io/badge/Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white"></a>
  <a href="mailto:mingchin.yuyu@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

<p align="center">
  The <a href="https://inspiring-ming.github.io/portfolio/">portfolio site</a> has one page per project: why it was built, the options weighed at each step, the choice made, and where it sits in the code.
</p>

<table>
<tr>
<td width="50%" valign="top">

### 🤖 Reporting Agent

The same question answered two ways over 937,000 metric rows: a fixed retrieval path (code decides what to fetch, then one model call) and a five-tool agent that decides its own calls under a turn cap. Every answer labels its source and withholds a figure the data does not support. For most questions the fixed path won on cost and testability; the agent paid off when a question needed chaining.

**[Design notes](https://inspiring-ming.github.io/portfolio/reporting-agent.html)** · [Code](https://github.com/Inspiring-Ming/Reporting-Agent-for-ESG) · [Demo page](https://inspiring-ming.github.io/Reporting-Agent-for-ESG/)
<br>`Python` `Anthropic API` `SQLite` `Docker` `21 tests`

</td>
<td width="50%" valign="top">

### 🧭 Portfolio Agent

The controls a bank would want before an agent touches its data. Three MCP servers behind one FastAPI gateway; a signed session token carries the caller's role; a trade that breaches a mandate limit waits for a second approver who is not the submitter; and a number check rejects any figure that did not come from the request or a tool result. It caught an invented figure in 4 of 21 drafts. Probes with forged tokens and wrong-role approvals did not get through.

**[Design notes](https://inspiring-ming.github.io/portfolio/portfolio-agent.html)** · [Code](https://github.com/Inspiring-Ming/AI-Agent-for-ESG) · [Demo page](https://inspiring-ming.github.io/AI-Agent-for-ESG/)
<br>`Claude` `MCP` `FastAPI` `Docker Compose`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🕸️ OntoMetric extraction

Asking an LLM to pull numbers out of long reports gave answers that looked right and often were not. I defined each metric in a knowledge graph (meaning, calculation, source) and had the model fill that instead. Accuracy went from under 10% to 65 to 90%, cost per validated result fell 48 times, and every figure carries its provenance.

**[Design notes](https://inspiring-ming.github.io/portfolio/ontometric.html)** · [Code](https://github.com/Inspiring-Ming/OntoMetric) · [Paper](https://arxiv.org/abs/2512.01289) · *IEEE ICKG 2026*
<br>`Knowledge graph` `Prompt design` `LLM evaluation` `Cost per result`

</td>
<td width="50%" valign="top">

### 🧱 Metric Knowledge Graph System

One shared set of 100+ metric definitions, 420,000 records loaded under a data contract, a REST API, and reports an auditor can follow back to the source row. The PhD system; the partner's analysts tested it. Published at IEEE ICWS 2026.

**[Design notes](https://inspiring-ming.github.io/portfolio/esg-metric-system.html)** · [Code](https://github.com/Inspiring-Ming/ESG-Metric-KG-System) · [Paper](https://doi.org/10.1109/ICWS72778.2026.00052)
<br>`RDF/SPARQL` `Data contracts` `Flask API` `Provenance`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📰 NewsImpact

An hourly news pipeline that checks whether a story is real and whether the stock moved more than its market. Event study against SPY and STW, Bayesian source reliability, a spend-capped model gateway, modules that talk only through typed events, 151 tests and 37 decision records in CI.

**[Design notes](https://inspiring-ming.github.io/portfolio/newsimpact.html)** · [Code](https://github.com/Inspiring-Ming/NewsImpact)
<br>`Python` `Statistics` `Bayesian` `GitHub Actions` `Docker`

</td>
<td width="50%" valign="top">

### 📊 Company Metrics Explorer

6.6M raw observations cleaned into a matrix of 57,771 companies by 95 metrics, then PCA and clustering to see what separates one company from another. It turned out to be disclosure, not performance: 84% of the environmental figures are vendor estimates. Served with a live SQL console.

**[Design notes](https://inspiring-ming.github.io/portfolio/esg-landscape.html)** · [Dashboard](https://huggingface.co/spaces/Inspiring-Ming/esg-landscape-explorer) · [Code](https://github.com/Inspiring-Ming/DataAnalysis_SQL-ML)
<br>`pandas` `scikit-learn` `SQL` `Streamlit`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚖️ LLM judge study

Two models scored the same 20 bank reports and disagreed on the gap (0.172 vs 0.464), so the score was tested before anyone used it: weight and prompt ablations, three-run stability, and 30 human-checked pairs. Accepted in Technological Forecasting and Social Change.

**[Design notes](https://inspiring-ming.github.io/portfolio/materiality-study.html)** · [Code](https://github.com/Inspiring-Ming/Quantifying-Materiality-Misalignment-Risk-) · [Results](https://inspiring-ming.github.io/Quantifying-Materiality-Misalignment-Risk-/)
<br>`LLM as judge` `Ablations` `Reproducibility`

</td>
<td width="50%" valign="top">

### 🎬 IMDb sentiment with TensorFlow

The standard Keras tutorial flattens the embedding layer and throws away word order. I ran three architectures on identical splits, with Word2Vec trained on the training split only. Average pooling won (0.838 accuracy, 0.840 F1) over both the tutorial and an LSTM.

**[Design notes](https://inspiring-ming.github.io/portfolio/imdb-sentiment.html)** · [Code](https://github.com/Inspiring-Ming/imdb-sentiment-dl)
<br>`TensorFlow/Keras` `Word2Vec` `Docker`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🛠 Toolkit

`Python` `SQL` `pandas` `scikit-learn` `TensorFlow` `Statistics`

`Anthropic API` `OpenAI` `Agents` `MCP` `Retrieval` `Knowledge graphs` `LLM evaluation`

`FastAPI` `Flask` `Docker` `GitHub Actions` `pytest` `Streamlit`

PhD in Computer Science and Engineering, UNSW (2026), on LLM and knowledge-graph systems that give traceable answers from long documents, with Cognitivo as industry partner. Two years in corporate banking before that. Teaching and research associate at UNSW and the University of Sydney since 2023.

**Published:** [TFSC 2026](https://scholar.google.com/citations?user=1nRQ9twAAAAJ&hl=en) · [IEEE ICWS 2026](https://doi.org/10.1109/ICWS72778.2026.00052) · HICSS-59 · [IEEE ICKG 2026](https://arxiv.org/abs/2512.01289) · [*Electronics* 2024](https://doi.org/10.3390/electronics13091719)

</td>
</tr>
</table>
