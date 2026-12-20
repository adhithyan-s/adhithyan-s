<!-- ═══════════ HEADER ═══════════ -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D0221,50:3A0CA3,100:7B2FF7&height=210&section=header&text=Adhithyan%20S&fontSize=56&fontColor=00F0FF&fontAlignY=36&desc=AI%20Engineering%20%C2%B7%20Data%20Engineering%20%C2%B7%20ML%20Engineering&descSize=17&descAlignY=58&animation=fadeIn" alt="Adhithyan S" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1000&color=F72585&center=true&vCenter=true&width=660&lines=Data+Engineer+%E2%86%92+AI+Engineer;Building+RAG%2C+agents+and+evals+that+ship.;Ingest+%E2%86%92+Retrieve+%E2%86%92+Generate+%E2%86%92+Evaluate+%E2%86%92+Deploy;MSc+Computing+(Data+Science)+%40+TU+Dublin" alt="Typing intro" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Dublin,%20Ireland-1A0B3D?style=flat-square&logo=googlemaps&logoColor=00F0FF" alt="Dublin, Ireland" />
  <a href="mailto:YOUR_EMAIL@gmail.com"><img src="https://img.shields.io/badge/Email-1A0B3D?style=flat-square&logo=gmail&logoColor=00F0FF" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-1A0B3D?style=flat-square" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Open%20to-DE%20%7C%20AI%20Eng%20%7C%20ML%20Eng%20%7C%20Data%20Science-7B2FF7?style=flat-square&labelColor=1A0B3D" alt="Open to DE, AI Engineering, ML Engineering and Data Science roles" />
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:F72585,50:7B2FF7,100:00F0FF&height=2" alt="" />

## 🧭 About me

I spent **2+ years as a Solution Engineer**, shipping software for real clients. Since then I've built data pipelines and ML systems end to end. Now I'm doing an **MSc in Computing (Data Science) at TU Dublin** and focusing on **AI engineering**: LLM applications, retrieval, agents and the evaluation and ops work that makes them reliable in production.

My rule for every project: no notebook-only demos. Everything I build has tests, measured results and documented design decisions, and it runs from a clean clone.

```python
class Adhithyan:
    role        = "AI Engineer (in progress) · Data Engineer · ML Engineer"
    experience  = "2+ yrs Solution Engineering / Software Development"
    studying    = "MSc Computing (Data Science) @ TU Dublin"
    based_in    = "Dublin, Ireland 🇮🇪"
    focus       = ["RAG & retrieval", "agents & MCP", "LLM evaluation",
                   "data pipelines", "MLOps / LLMOps"]
    open_to     = ["Data Engineering", "AI Engineering", "ML Engineering",
                   "Data Science (entry level)"]
```

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:F72585,50:7B2FF7,100:00F0FF&height=2" alt="" />

## 🛠️ Now building

An **AI engineering portfolio** that grows one system step by step: a question-answering assistant over Irish public information (Citizens Information, Revenue guidance and Irish legislation). It starts as a simple RAG app and ends as a deployed, monitored and evaluated product.

<details>
<summary><b>See the roadmap (P1 → P7)</b></summary>
<br/>

| | Project | What it adds | Status |
|---|---|---|---|
| P1 | Document Q&A (RAG) MVP | Embeddings, chunking, pgvector, FastAPI | 🔜 Up next |
| P2 | Evaluation harness | Golden test sets, retrieval metrics, LLM-as-judge | ⬜ Planned |
| P3 | Production-grade RAG | Hybrid search, reranking, citations, tracing | ⬜ Planned |
| P4 | Tool-using agent + MCP server | Tool calling, agent state, guardrails | ⬜ Planned |
| P5 | Deploy & monitor | Docker, CI/CD, AWS, cost and latency dashboards | ⬜ Planned |
| P6 | Fine-tuning vs RAG vs prompting | LoRA/QLoRA, open-model serving, measured comparison | ⬜ Planned |
| P7 | Capstone | Research-grade evaluation, safety and red-teaming | ⬜ Planned |

</details>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:F72585,50:7B2FF7,100:00F0FF&height=2" alt="" />

## 🗂️ Data & ML projects

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🏠 <a href="https://github.com/adhithyan-s/irish-housing-observatory">Irish Housing Observatory</a></h3>
      A serverless AWS pipeline that brings Ireland's public housing data (CSO, RTB, Property Price Register) into one place. Lambda ingestion feeds an S3 medallion lake built with Glue PySpark. Athena serves it through a REST API and a <a href="https://zestybutterfly164.grafana.net/public-dashboards/c1be1ce5a8e84346a55aaf3c51dd0df6">live Grafana dashboard</a>.
      <br/><br/>
      <b>📊 171 tests · runs for under $3/month</b>
      <br/><br/>
      <code>Lambda</code> <code>Glue</code> <code>Athena</code> <code>Step Functions</code> <code>Grafana</code>
    </td>
    <td width="33%" valign="top">
      <h3>💳 <a href="https://github.com/adhithyan-s/india-upi-payments-analytics">India UPI Payments Analytics</a></h3>
      A batch ELT pipeline that models India's UPI payments network. It loads 180K+ synthetic transactions into a partitioned MinIO data lake, builds a dbt star schema in PostgreSQL, and shows the results in 17 Grafana KPI panels.
      <br/><br/>
      <b>📊 46 dbt tests in CI · idempotent at every layer</b>
      <br/><br/>
      <code>dbt</code> <code>PostgreSQL</code> <code>MinIO</code> <code>Docker</code> <code>GitHub Actions</code>
    </td>
    <td width="33%" valign="top">
      <h3>🧫 <a href="https://github.com/adhithyan-s/amr-early-warning">AMR Early Warning</a></h3>
      An ML system that forecasts antibiotic resistance two years ahead across 31 European countries, trained on 25 years of ECDC surveillance data. Results are served through a FastAPI endpoint and a Streamlit app.
      <br/><br/>
      <b>📊 LightGBM MAE 3.6 pp, R² 0.92 · 51 tests</b>
      <br/><br/>
      <code>LightGBM</code> <code>MLflow</code> <code>FastAPI</code> <code>Streamlit</code> <code>Docker</code>
    </td>
  </tr>
</table>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:F72585,50:7B2FF7,100:00F0FF&height=2" alt="" />

## 🧰 Toolbox

**Languages & analysis**<br/>
<img src="https://img.shields.io/badge/Python-1A0B3D?style=for-the-badge&logo=python&logoColor=00F0FF" alt="Python" />
<img src="https://img.shields.io/badge/Pandas-1A0B3D?style=for-the-badge&logo=pandas&logoColor=00F0FF" alt="Pandas" />
<img src="https://img.shields.io/badge/NumPy-1A0B3D?style=for-the-badge&logo=numpy&logoColor=00F0FF" alt="NumPy" />
<img src="https://img.shields.io/badge/scikit--learn-1A0B3D?style=for-the-badge&logo=scikitlearn&logoColor=00F0FF" alt="scikit-learn" />
<img src="https://img.shields.io/badge/Jupyter-1A0B3D?style=for-the-badge&logo=jupyter&logoColor=00F0FF" alt="Jupyter" />

**Data engineering**<br/>
<img src="https://img.shields.io/badge/AWS-1A0B3D?style=for-the-badge" alt="AWS" />
<img src="https://img.shields.io/badge/dbt-1A0B3D?style=for-the-badge" alt="dbt" />
<img src="https://img.shields.io/badge/PostgreSQL-1A0B3D?style=for-the-badge&logo=postgresql&logoColor=00F0FF" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/MinIO-1A0B3D?style=for-the-badge&logo=minio&logoColor=00F0FF" alt="MinIO" />
<img src="https://img.shields.io/badge/Docker-1A0B3D?style=for-the-badge&logo=docker&logoColor=00F0FF" alt="Docker" />
<img src="https://img.shields.io/badge/Grafana-1A0B3D?style=for-the-badge&logo=grafana&logoColor=00F0FF" alt="Grafana" />

**ML & serving**<br/>
<img src="https://img.shields.io/badge/LightGBM-1A0B3D?style=for-the-badge" alt="LightGBM" />
<img src="https://img.shields.io/badge/MLflow-1A0B3D?style=for-the-badge&logo=mlflow&logoColor=00F0FF" alt="MLflow" />
<img src="https://img.shields.io/badge/FastAPI-1A0B3D?style=for-the-badge&logo=fastapi&logoColor=00F0FF" alt="FastAPI" />
<img src="https://img.shields.io/badge/Streamlit-1A0B3D?style=for-the-badge&logo=streamlit&logoColor=00F0FF" alt="Streamlit" />

**Learning now: AI engineering**<br/>
<img src="https://img.shields.io/badge/pgvector-2A1065?style=for-the-badge&logo=postgresql&logoColor=F72585" alt="pgvector" />
<img src="https://img.shields.io/badge/LangGraph-2A1065?style=for-the-badge&logo=langgraph&logoColor=F72585" alt="LangGraph" />
<img src="https://img.shields.io/badge/MCP-2A1065?style=for-the-badge&logo=modelcontextprotocol&logoColor=F72585" alt="Model Context Protocol" />
<img src="https://img.shields.io/badge/Hugging%20Face-2A1065?style=for-the-badge&logo=huggingface&logoColor=F72585" alt="Hugging Face" />
<img src="https://img.shields.io/badge/Ollama-2A1065?style=for-the-badge&logo=ollama&logoColor=F72585" alt="Ollama" />

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:F72585,50:7B2FF7,100:00F0FF&height=2" alt="" />

## 🐍 Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adhithyan-s/adhithyan-s/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/adhithyan-s/adhithyan-s/output/snake.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/adhithyan-s/adhithyan-s/output/snake.svg" />
</picture>

<!-- ═══════════ FOOTER ═══════════ -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:7B2FF7,100:0D0221&height=110&section=footer" alt="" />
