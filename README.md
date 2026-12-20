<!-- Palette: Violet dusk. One neutral, one accent.
     Indigo night #1E1B2E (banner, badges) · Violet #8B5CF6
     Accent text: #6D28D9 on light theme, #A78BFA on dark theme -->

<!-- ═══════════ HEADER ═══════════ -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=1E1B2E&height=190&section=header&text=Adhithyan%20S&fontSize=56&fontColor=FFFFFF&fontAlignY=42&desc=AI%20Engineering%20%C2%B7%20Data%20Engineering%20%C2%B7%20ML%20Engineering&descSize=17&descAlignY=68&animation=fadeIn" alt="Adhithyan S" />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1000&color=A78BFA&center=true&vCenter=true&width=660&lines=Data+Engineer+%E2%86%92+AI+Engineer;Building+RAG%2C+agents+and+evals+that+ship.;Ingest+%E2%86%92+Retrieve+%E2%86%92+Generate+%E2%86%92+Evaluate+%E2%86%92+Deploy;MSc+Computing+(Data+Science)+%40+TU+Dublin" />
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1000&color=6D28D9&center=true&vCenter=true&width=660&lines=Data+Engineer+%E2%86%92+AI+Engineer;Building+RAG%2C+agents+and+evals+that+ship.;Ingest+%E2%86%92+Retrieve+%E2%86%92+Generate+%E2%86%92+Evaluate+%E2%86%92+Deploy;MSc+Computing+(Data+Science)+%40+TU+Dublin" alt="Typing intro" />
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Dublin,%20Ireland-1E1B2E?style=flat-square&logo=googlemaps&logoColor=A78BFA" alt="Dublin, Ireland" />
  <a href="mailto:adhithyan.santhosh.work@gmail.com"><img src="https://img.shields.io/badge/Email-1E1B2E?style=flat-square&logo=gmail&logoColor=A78BFA" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/adhithyansanthosh"><img src="https://img.shields.io/badge/LinkedIn-1E1B2E?style=flat-square" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Open%20to-DE%20%7C%20AI%20Eng%20%7C%20ML%20Eng%20%7C%20Data%20Science-6D28D9?style=flat-square&labelColor=1E1B2E" alt="Open to Data Engineering, AI Engineering, ML Engineering and Data Science roles" />
</p>

## 🧭 About me

I spent **2+ years as a Solution Engineer**, shipping software for real clients. Since then I've built data pipelines and ML systems end to end. Now I'm doing an **MSc in Computing (Data Science) at TU Dublin** and focusing on **AI engineering**: LLM applications, retrieval, agents and the evaluation and ops work that makes them reliable in production.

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

## 🧰 Toolbox

**Languages & analysis**<br/>
<img src="https://img.shields.io/badge/Python-1E1B2E?style=for-the-badge&logo=python&logoColor=A78BFA" alt="Python" />
<img src="https://img.shields.io/badge/Pandas-1E1B2E?style=for-the-badge&logo=pandas&logoColor=A78BFA" alt="Pandas" />
<img src="https://img.shields.io/badge/NumPy-1E1B2E?style=for-the-badge&logo=numpy&logoColor=A78BFA" alt="NumPy" />
<img src="https://img.shields.io/badge/scikit--learn-1E1B2E?style=for-the-badge&logo=scikitlearn&logoColor=A78BFA" alt="scikit-learn" />
<img src="https://img.shields.io/badge/Jupyter-1E1B2E?style=for-the-badge&logo=jupyter&logoColor=A78BFA" alt="Jupyter" />

**Data engineering**<br/>
<img src="https://img.shields.io/badge/AWS-1E1B2E?style=for-the-badge" alt="AWS" />
<img src="https://img.shields.io/badge/dbt-1E1B2E?style=for-the-badge" alt="dbt" />
<img src="https://img.shields.io/badge/PostgreSQL-1E1B2E?style=for-the-badge&logo=postgresql&logoColor=A78BFA" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/MinIO-1E1B2E?style=for-the-badge&logo=minio&logoColor=A78BFA" alt="MinIO" />
<img src="https://img.shields.io/badge/Docker-1E1B2E?style=for-the-badge&logo=docker&logoColor=A78BFA" alt="Docker" />
<img src="https://img.shields.io/badge/Grafana-1E1B2E?style=for-the-badge&logo=grafana&logoColor=A78BFA" alt="Grafana" />

**ML & serving**<br/>
<img src="https://img.shields.io/badge/LightGBM-1E1B2E?style=for-the-badge" alt="LightGBM" />
<img src="https://img.shields.io/badge/MLflow-1E1B2E?style=for-the-badge&logo=mlflow&logoColor=A78BFA" alt="MLflow" />
<img src="https://img.shields.io/badge/FastAPI-1E1B2E?style=for-the-badge&logo=fastapi&logoColor=A78BFA" alt="FastAPI" />
<img src="https://img.shields.io/badge/Streamlit-1E1B2E?style=for-the-badge&logo=streamlit&logoColor=A78BFA" alt="Streamlit" />

**Learning now: AI engineering**<br/>
<img src="https://img.shields.io/badge/pgvector-6D28D9?style=for-the-badge&logo=postgresql&logoColor=FFFFFF" alt="pgvector" />
<img src="https://img.shields.io/badge/LangGraph-6D28D9?style=for-the-badge&logo=langgraph&logoColor=FFFFFF" alt="LangGraph" />
<img src="https://img.shields.io/badge/MCP-6D28D9?style=for-the-badge&logo=modelcontextprotocol&logoColor=FFFFFF" alt="Model Context Protocol" />
<img src="https://img.shields.io/badge/Hugging%20Face-6D28D9?style=for-the-badge&logo=huggingface&logoColor=FFFFFF" alt="Hugging Face" />
<img src="https://img.shields.io/badge/Ollama-6D28D9?style=for-the-badge&logo=ollama&logoColor=FFFFFF" alt="Ollama" />

## 🐍 Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adhithyan-s/adhithyan-s/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/adhithyan-s/adhithyan-s/output/snake.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/adhithyan-s/adhithyan-s/output/snake.svg" />
</picture>

<!-- ═══════════ FOOTER ═══════════ -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=1E1B2E&height=40&section=footer" alt="" />
