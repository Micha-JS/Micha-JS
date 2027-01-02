# Hi, I'm Micha 👋

**Analytics Engineer** — I build data pipelines and the tested models on top of them, from the raw source to the number someone decides with.

Business Computer Scientist by training, with four years of writing code professionally. I work across analytics engineering and data engineering, and I treat both as software: typed, tested, reviewed and reproducible.

The projects below show one side each: modelling and analytics, a streaming pipeline, and a published Python package.

---

## 🔭 Featured projects

### ⚡ [energy-platform](https://github.com/Micha-JS/energy-platform)
A data platform for the German electricity market that asks: is it worth letting a forecast decide when a home battery charges?

Dagster loads day-ahead prices (SMARD) and weather into Postgres, and dbt turns them into tested marts. On top sit a **battery dispatch optimizer**, **tariff comparisons** and **forecasts** for solar generation and load, shown in a Streamlit dashboard. In the demo the answer is no, and the README explains why.

Household and battery data are synthetic, so you can clone it and run the full stack without any credentials.

`dbt` · `SQL` · `Python` · `Dagster` · `PostgreSQL` · `Streamlit` · `Docker` · `optimization` · `forecasting`

### 🌱 [planter-telemetry](https://github.com/Micha-JS/planter-telemetry)
A streaming pipeline for plant sensors, from MQTT message to dashboard, that predicts when a planter runs dry.

An async Python service checks every message against a schema, sets broken ones aside and stores the rest in TimescaleDB. Duplicates and replays change nothing, and CI proves it. Grafana dashboards are set up entirely from code.

It starts with a single `docker compose up`. A simulator provides the sensor data by default; real ESP32 hardware can be connected.

`Python` · `asyncio` · `MQTT` · `Pydantic` · `TimescaleDB` · `Grafana` · `Docker Compose`

### 🖨️ [will-it-print](https://github.com/Micha-JS/will-it-print)
A Python package and command-line tool that checks 3D-print files.

Reads an STL or 3MF and flags open meshes, thin walls, steep overhangs and long bridges before you slice, with a picture showing where and what to change. Alpha, on [PyPI](https://pypi.org/project/will-it-print/).

`Python` · `NumPy` · `SciPy` · `CLI` · `3D printing`

---

## 🛠️ What I work with

| | |
|---|---|
| **Languages** | Python, SQL, a bit of R |
| **Modelling & analytics** | dbt, SQLMesh, dimensional modelling, warehouse design, data tests, pandas, Streamlit |
| **Pipelines** | Dagster, Prefect, ETL/ELT design, idempotent ingestion, MQTT |
| **Storage** | PostgreSQL, TimescaleDB, DuckDB, DuckLake, SQLite |
| **Engineering** | Docker, Git, GitHub Actions, pytest, type hints, code review |
| **ML** | scikit-learn, time-series forecasting, feature engineering |
| **LLM tooling** | Langfuse |
| **Hardware & IoT** | ESP32, MQTT, ESPHome, CadQuery, FDM printing |

---

## 🌍 Beyond the terminal

I care about the environment — plants, the sea, and the unglamorous engineering that actually decarbonises things. Most of my side projects end up somewhere near that theme, whether it's shifting a battery's charge window into the cheap, green hours or keeping a plant alive with less water.

I also design parametric CAD models and cast concrete bowls from 3D-printed molds.

⚡ **Fun fact:** I model data, but also clay.

👯 Happy to collaborate on projects around energy, sustainability, or sensors that measure something real.

---

📫 [LinkedIn](https://www.linkedin.com/in/michajs/)
