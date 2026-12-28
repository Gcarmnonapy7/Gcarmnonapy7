# Gabriel Carmona

Data Engineer at Avanade, focused on distributed systems, scalable data platforms, and cloud infrastructure. I enjoy building software that explores the intersection of computer science, mathematics, and engineering.

My professional work revolves around designing reliable data architectures. Outside work, I'm interested in systems programming, parallel computing, machine learning, and computational physics.

**Highlights:**

- Data Engineering Analyst at Avanade, working with Microsoft Fabric, Azure, Apache Spark, Python, and SQL.
- Microsoft Certified: Fabric Data Engineer Associate (DP-700).
- Creator of [MorphosML](https://github.com/MorphosML/MorphosML), a C++17 machine learning library with Python bindings.
- Studying Computer Science at FIAP, and volunteering with Statistics Without Borders.

---

## What I'm building

My interests go beyond working with data platforms. I enjoy implementing software from the ground up to understand the algorithms, architecture, and computational principles behind it.

### [MorphosML](https://github.com/MorphosML/MorphosML)

A machine learning library with a C++17 core and Python bindings, written from first principles.

- KNN, linear regression, and logistic regression, with AVX2/FMA SIMD kernels and OpenMP parallelism.
- Zero-copy NumPy interoperability.
- Out-of-core data loading: memory-mapped files, asynchronous prefetching, and resumable cursors.
- Numerical differentiation and integration.

**Stack:** C++17, Python, pybind11, NumPy, OpenMP, CMake. Available on [PyPI](https://pypi.org/project/morphosml/).

### [Space Debris & Satellite Lifecycle Warehouse](https://github.com/Gcarmnonapy7/celestrack_project)

A batch ELT lakehouse that runs locally and tracks about 71,000 cataloged objects launched into Earth orbit since 1957.

- Daily Parquet snapshots loaded into S3 (LocalStack) with dlt.
- Star schema, SCD Type 2 history, and automated data tests in dbt.
- Airflow orchestration, with infrastructure and Grafana alerts managed in Terraform.

**Stack:** Python, DuckDB, dbt, dlt, Airflow, Terraform, Grafana.

### [OpenFlow](https://github.com/MorphosML/lightweight_transformations_plataform)

A data transformation platform and medallion lakehouse studio that picks its engine by dataset size: DuckDB or pandas for small data, PySpark for larger workloads.

**Stack:** Python, FastAPI, DuckDB, pandas, PySpark.

### [Robot Simulation Environment](https://github.com/Gcarmnonapy7/virtual-robot-simulation-environment)

A Python package for simulating and training robot arms. In simulation, a 5-DOF arm finds a cube with a camera, then picks and places it, with 99% success over 200 episodes.

**Stack:** Python, MuJoCo, Gymnasium, Stable-Baselines3.

### [Geant4 Bench Lab](https://github.com/Gcarmnonapy7/GEANT4_REA)

A research benchmark of the ray-box distance calculation in Geant4 particle-transport simulations. The C++ baselines are done; the comparison with a formally verified kernel comes next.

**Stack:** C++, Python, Geant4, CMake.

---

## Engineering interests

**Data Engineering**

Designing scalable ingestion pipelines, distributed transformations, and analytical data platforms. Particularly interested in lakehouse architecture, Delta Lake, and data reliability.

**Distributed Systems**

Understanding concurrency, parallel execution, synchronization, fault tolerance, and the internal architecture of distributed computing engines.

**Systems Programming**

Exploring C++, memory management, computational optimization, algorithms, and software architecture.

**Scientific Computing**

Numerical methods, mathematical modeling, machine learning, computational physics, and simulation software.

---

## Tech stack

**Languages:** Python, C++, SQL, Julia, Rust, Bash.

**Data Engineering:** Microsoft Fabric, Apache Spark, PySpark, Delta Lake, OneLake, Azure Data Factory, Databricks, dbt, Airflow.

**Machine Learning:** NumPy, Pandas, Polars, scikit-learn, PyTorch, TensorFlow, XGBoost, Stable-Baselines3.

**Databases:** PostgreSQL, MySQL, DuckDB, Apache Iceberg.

**Infrastructure:** Azure, Docker, Terraform, Grafana, Linux, Git, GitHub Actions.

**Development:** CMake, pybind11, OpenMP, VS Code, Jupyter.

---

## Currently exploring

- Distributed systems internals and fault tolerance.
- Parallel computing and concurrency models.
- High-performance computing and memory optimization.
- Database storage engines and query execution.
- Numerical methods and computational physics.
- Machine learning algorithms and mathematical foundations.
- Robotics simulation and reinforcement learning.
- MLOps and production machine learning infrastructure.

I believe the best way to understand a technology is to build something with it, experiment with its internals, and contribute to the ecosystem around it.

---

## GitHub Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Gcarmnonapy7&show_icons=true&hide_border=true&bg_color=0B0F19&title_color=60A5FA&icon_color=60A5FA&text_color=94A3B8" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Gcarmnonapy7&layout=compact&hide_border=true&bg_color=0B0F19&title_color=60A5FA&text_color=94A3B8" height="165"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Gcarmnonapy7&theme=dark&hide_border=true&background=0B0F19&ring=60A5FA&fire=60A5FA&currStreakLabel=60A5FA"/>
</p>

---

## Connect

- **GitHub:** [Gcarmnonapy7](https://github.com/Gcarmnonapy7)
- **LinkedIn:** [Gabriel Carmona](https://www.linkedin.com/in/gabriel-carmona-py765/)
- **Email:** gabrielcarmonabittencourtpy@gmail.com
- **Location:** São Paulo, Brazil (UTC-3)

Always open to interesting engineering problems, open-source collaboration, and conversations about computing, data, and science.
