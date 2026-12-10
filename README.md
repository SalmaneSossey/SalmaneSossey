![Salmane Sossey — AI Engineer building end-to-end AI systems, from data pipelines to model training and deployment](assets/profile-header.png)

I'm **Salmane Sossey**, an **AI engineer** based in Casablanca, Morocco. I build intelligent systems end to end, starting with the data pipelines behind each model. I turn raw data into clean, validated, versioned datasets, train and evaluate models on them, and deploy those models through APIs. My work spans natural language processing, computer vision, and decision support.

**Get in touch about AI engineering roles** · [Email me](mailto:sosseysalmane@gmail.com) · [LinkedIn](https://www.linkedin.com/in/salmane-sossey-65a09a232/)

## Selected engineering work

### Darija Health NLP · Multilingual retrieval and inference

I built a retrieval-augmented assistant for questions about Moroccan public health services. It cites official sources and abstains when it cannot retrieve a relevant passage. For the project's separate medical specialty classifier, I ported the scikit-learn SVM to Rust. It matched the original predictions on **all 9,965 held-out examples** and ran **51.8× faster** in an isolated, single-input warm inference benchmark. [RAG implementation](https://github.com/SalmaneSossey/darija-health-nlp#public-health-guidance-with-rag) · [Inference benchmarks](https://github.com/SalmaneSossey/darija-health-nlp#agreement-and-determinism)

### VeriClaim · Auditable insurance claims

For Team Argonath's HackShield prototype, I implemented a local pipeline that extracts evidence from a claim form and repair estimate, links findings to policy clauses, and routes cases for review. The baseline matched the expected coverage decision and review route on **all four public development cases**. Each finding links back to the evidence a reviewer needs to check it. [My merged implementation](https://github.com/SalmaneSossey/HackShield-Graduate-Hackathon-2026-Data-AI-Challenge/pull/2) · [Run the prototype](https://github.com/SalmaneSossey/HackShield-Graduate-Hackathon-2026-Data-AI-Challenge/tree/BRANCH_Argonath)

### Pulsaride · Event-driven medical dispatch

I co-developed the dispatch backend and compared four ways to assign requests to available professionals. In a **20-request simulation**, composite scoring and round-robin both served every request. Composite scoring made the first offer in **3.19 seconds on average**, compared with 4.92 seconds for round-robin. I also contributed the dispatch control room and 11 synthetic scenarios that test the integration with Darija Health NLP. [Evaluation report](https://github.com/ihssan16/pulsaride-medicale-dispatch-engine/blob/v1.0.1/docs/EVALUATION_PROTOCOL.md) · [Merged contribution](https://github.com/ihssan16/pulsaride-medicale-dispatch-engine/pull/4)

### Teledermatology · Computer vision and MLOps

I connected a skin-lesion model to an Android prototype and a clinician review interface. I tracked experiments in MLflow and kept each patient's images in a single data split. On the PAD-UFES-20 test set, the selected multimodal model reached **89.0% recall for high-risk cases** and **0.690 macro-F1**. [Model evaluation](https://github.com/SalmaneSossey/mlops-teledermatology/blob/main/reports/final_report_assets.md) · [Demo screenshots](https://github.com/SalmaneSossey/mlops-teledermatology#demo-screenshots)

## Tools I use

**Models and retrieval** · Python, PyTorch, scikit-learn, Hugging Face Transformers, TF-IDF, Rust/PyO3

**APIs and distributed systems** · FastAPI, Java, Spring Boot, Kafka, PostgreSQL, Redis

**Evaluation and delivery** · MLflow, DVC, Docker, GitHub Actions

I also built **TechAware**, which selects arXiv papers, summarizes them with BART, and delivers a daily digest over Telegram. [Explore TechAware](https://github.com/SalmaneSossey/TechAware)
