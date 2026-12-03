### Real-Time ML Ingestion & Inference Framework - Project Overview

**Problem:** Client-side model execution created training-serving skew due to inconsistent data formats between edge devices and training
pipelines, leading to inaccurate real-time predictions and inefficient marketing ad spend.

**Solution:** 
- Optimized marketing ad spend by 20% through the implementation of a streaming inference system that eliminated training-serving skew via unified signal ingestion and feature engineering.
- Established a hybrid on-premises-to-cloud pipeline using AWS SageMaker to deploy and expose model endpoints.
- Leveraged AWS Glue (PySpark) and Apache Airflow for feature engineering and persistent storage in AWS ElastiCache (Redis OSS).
- Engineered a high-throughput Python model-serving layer containerized via Docker on AWS EKS/Fargate, maintaining sub-second latency for synchronized feature retrieval and real-time model querying.

<p align="center">
  <a href="real-time-ml-ingestion-inference-framework.svg" target="_blank">
    <img src="real-time-ml-ingestion-inference-framework.svg" alt="System Architecture SVG" width="100%">
  </a>
  <br>
  <em>(Click image to open high-resolution SVG for infinite zoom)</em>
</p>

---

### 📂 Technical Assets
For offline viewing or specific zoom requirements, choose a format below:

* **[Scalable Vector (SVG)](real-time-ml-ingestion-inference-framework.svg)** - Recommended for mobile & browser zooming.
* **[Document Version (PDF)](real-time-ml-ingestion-inference-framework.pdf)** - Recommended for printing. 
