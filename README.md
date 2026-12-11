## Maryam Mahaboob

B.Sc. Data Science and AI, University of Doha for Science and Technology (UDST), Qatar; graduated June 2026. Looking for data analyst and data/AI roles.

I work on data projects that start from a real question, compare every model with simple baselines, and report the result even when the baseline wins. My repos include SQL and Python analysis of 95,808 e-commerce orders, 2,287,427 UK road collisions reconciled exactly with official totals, PySpark on 4,888,168 flights and a PyTorch image classifier with a public demo. Each of my own repos has automated tests, CI, a results section with baselines and an honest list of limitations. I have also co-authored two scoping review manuscripts and completed two internships in Qatar in 2026.

### Projects

**Data analysis and statistics**

- [Olist Customer Satisfaction](https://github.com/maryam843/olist-customer-satisfaction): how late deliveries relate to review scores across 95,808 orders, with DuckDB SQL and a leakage-safe XGBoost model. Orders 4 to 7 days late averaged 2.11 stars, against 4.29 for orders that arrived early.
- [UK Road Collision Analytics](https://github.com/maryam843/uk-road-collision-analytics): 2,287,427 official collisions in Great Britain, with crash hotspots compared by count and by risk per vehicle-km. The cleaned data shows a 0.000% difference from the official table RAS0101.
- [IoT Indoor Air Quality Forecasting](https://github.com/maryam843/iot-indoor-air-quality-forecasting): an Arduino sensor node, 1,854,356 raw readings rebuilt into a 21,016-row 1-minute dataset, and forecasts checked against naive baselines. For next-minute VOC, a Random Forest reaches R² 0.9709, below 0.9886 for repeating the last value.

**Data science and machine learning**

- [Waste Image Classification](https://github.com/maryam843/waste-image-classification): a PyTorch waste-photo classifier with a hash-pinned split, McNemar tests and Grad-CAM, plus a [live demo](https://huggingface.co/spaces/Maryamdafc/waste-image-classification). A frozen ResNet-18 reaches 0.843 test accuracy on 298 TrashNet test photos, against 0.510 for logistic regression on pixels.
- [WiFi Indoor Localization](https://github.com/maryam843/wifi-indoor-localization): building, floor and position from one WiFi scan, tested on scans recorded about four months later. The floor is right for 0.9190 of scans, against 0.8965 for a kNN baseline.
- [Flight Departure Delay Prediction with PySpark](https://github.com/maryam843/flight-departure-delay-prediction-pyspark): Spark MLlib models that predict departure delays of 15 minutes or more for 4,888,168 flights. Gradient Boosted Trees reach AUC-ROC 0.7011 on a random split, but on later months a simple history baseline matches them (0.6278 against 0.6268).
- [OryxEye](https://github.com/maryam843/OryxEye): a nature explorer web app for kids aged 6 to 12, where trained models name animals and plants and an LLM writes a short lesson. The animal model reaches 94.45% validation top-1 accuracy over 90 classes, against 87.90% for MobileNetV2.

**Big data and performance**

- [Python Concurrency Benchmarks](https://github.com/maryam843/python-concurrency-benchmarks): when threads, processes and MPI make Python faster, with every parallel answer checked against the sequential one. MPI with 4 ranks was 2.61x faster on a pipeline over 48,722,602 NYC taxi trips.
- [Parallel MRI Image Pipeline](https://github.com/maryam843/parallel-mri-image-pipeline): a brain MRI filter and texture-feature pipeline parallelised with multiprocessing, plus a near-duplicate check for train/test leakage in a public dataset. The filter stage runs 2.34x faster on 4 processes, with output identical to the sequential run.
- [Route Optimisation: Genetic Algorithm vs Standard Route Solvers](https://github.com/maryam843/route-optimisation-genetic-algorithm): a genetic algorithm compared fairly with nearest neighbour, 2-opt and OR-Tools for van routes, plus an MPI island model. The islands return identical routes and run 3.45 times faster with 4 MPI processes.
- [Maze Pathfinding, Sequential and Distributed](https://github.com/maryam843/maze-pathfinding-distributed): BFS, A* and wall followers, run sequentially and with multiprocessing, MPI and Celery on RabbitMQ. BFS and A* find the shortest route, 127 moves, against 1,279 for the right-hand wall follower.

**Web and backend**

- [Student Request Portal](https://github.com/maryam843/student-request-portal): a Node.js, Express and MongoDB portal where students send requests to their Head of Department, with role-based logins and tested security controls. 75 automated tests pass on GitHub Actions.
- [PortalPlus](https://github.com/maryam843/PortalPlus): a Next.js student portal with textbook and calculator lending, certificate storage, a campus map and a 5-level green-IT course. 21 Vitest API tests run in CI against an in-memory MongoDB.

### Research

- **Sustainability awareness in higher education computing curricula: a scoping review.** Second of five authors. JBI guidance and PRISMA-ScR: 415 records from 7 databases, 16 studies, 9 themes and a framework. Under peer review at Discover Sustainability (Springer Nature).
- **Islamic mental health interventions across delivery modalities: a scoping review.** Shared third authorship (equal contribution). JBI guidance and PRISMA-ScR, mapping interventions across traditional, digital, AI-supported and hybrid delivery. Manuscript in preparation for journal submission.
- **EARS: identifying emerging airline routes from web signals.** Student researcher, UDST Student Research Program (team of 4 students). Phase 1 systematic literature review of 15 empirical studies (Kitchenham guidelines, PRISMA); poster presented at the 1st Student Research Program (SRP) Showcase AY2025/2026 (June 2026), with a Certificate of Recognition.

### Experience

- **Data and AI Engineer, Sakina AI** (Doha, Qatar; internship; May 2026 to Sep 2026). Work placement through the QSTP Work Placement Program at a health-tech startup that develops AI tools for mental health clinicians in Qatar. Built Python data pipelines and LLM tools for Arabic and English mental health data: a pipeline that collects Q&A data, machine-translates it between Arabic and English and checks each row against the source, an LLM pipeline that turns a simulated therapy session into a knowledge graph, and a non-diagnostic report prototype for clinicians.
- **Nanmo** (Doha, Qatar; internship, hybrid; Apr 2026 to Aug 2026). An EdTech startup at the Digital Incubation Center.
  - **Full Stack Developer** (Jun to Aug 2026): led the intern engineering team and built and owned the backend API of the platform's MVP in Node.js and Express on Supabase (PostgreSQL), with role-based access and row-level security.
  - **Applied AI Engineer** (Apr to Jun 2026): led the audio translation stream for a Ministry of Interior multilingual content project, with a Python pipeline (Whisper speech-to-text, a translation API, text-to-speech) that turns Arabic public-safety videos into Hindi audio.

### Tools

- **Data analysis:** Python, pandas, Power BI, NumPy, SQL (DuckDB, PostgreSQL), data cleaning and reconciliation, matplotlib, seaborn, statistical modelling (GLMs), time series forecasting (ARIMA, ETS, Prophet), spatial statistics (H3, Gi\*)
- **Machine learning and AI:** scikit-learn, XGBoost, LightGBM, PyTorch, SHAP, Grad-CAM, model evaluation against baselines, leakage-safe validation, LLM APIs with output validation
- **Big data and performance:** PySpark, multiprocessing, MPI (mpi4py), Celery and RabbitMQ, profiling and benchmarking
- **Engineering:** pytest, GitHub Actions, Node.js, Express, MongoDB, Supabase (PostgreSQL), Git
- **Research:** scoping reviews (JBI, PRISMA-ScR), data extraction and thematic analysis, academic writing

### Contact

- LinkedIn: [linkedin.com/in/maryammahaboob](https://www.linkedin.com/in/maryammahaboob/)
- E-mail: [maryammahaboob0483@gmail.com](mailto:maryammahaboob0483@gmail.com)
