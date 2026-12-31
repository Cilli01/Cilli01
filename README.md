# Caio Cesar

**Data Science · Machine Learning · E-commerce**  
São Paulo, Brazil  ·  [LinkedIn](https://www.linkedin.com/in/caio-cesar-ccs/)

I manage four marketplaces at Loungerie. My work starts with questions like “Why did average order value fall?” and “Which products should we promote next?” I bring five years of experience in digital retail to my work with data.

My postgraduate studies in Machine Learning Engineering at FIAP focus on building, evaluating and deploying models. I'm especially interested in customer behavior, demand forecasting and pricing.

## Selected postgraduate projects

### [E-commerce · Estimating transactions per visitor](https://github.com/Cilli01/ecommerce-recommender-mlops)

How closely do product views and cart additions track purchases? We compared five regression models on visitor activity from RetailRocket. The dataset contains about **2.75 million events** before filtering.

| Validation metric ↓ | Baseline | Random Forest | KNN |
| --- | ---: | ---: | ---: |
| Mean absolute error | 0.2017 | **0.1004** | 0.1060 |
| Root mean squared error | 1.5448 | 0.6104 | **0.5891** |

Random Forest cut mean absolute error by **50%** relative to the baseline. KNN performed best when larger errors carried more weight. The estimates cover the observed period. Forecasting future purchases would require a separate time window.

[Watch the demo](https://youtu.be/zhFcVT0Ukbw) · [Read the model card](https://github.com/Cilli01/ecommerce-recommender-mlops/blob/main/docs/model_card.md)

`Python` `scikit-learn` `PyTorch` `MLflow` `DVC`

### [Clinical NLP · Classifying reports by urgency](https://github.com/Cilli01/clinical-triage-mlops)

Could we reduce inference time while preserving classification quality? Our FIAP team compared two ways to run the same three-class model on **50 reports**.

| Benchmark | scikit-learn | ONNX Runtime |
| --- | ---: | ---: |
| Mean latency | 72.87 ms | **2.44 ms** |
| Macro F1 | 0.52 | 0.52 |

Inference was about **30× faster** with ONNX Runtime. Macro F1 remained at 0.52, so improving classification quality remains a priority for this academic prototype.

[Watch the demo](https://youtu.be/wEQvHNZBo2E) · [Explore the architecture](https://github.com/Cilli01/clinical-triage-mlops#visão-geral-da-arquitetura)

`NLP` `FastAPI` `ONNX Runtime` `Docker` `GitHub Actions`

## Team contributions

| Project | My contribution |
| --- | --- |
| [Credit scoring and drift monitoring](https://github.com/ovitortadeu/credit-scoring-drift-mlops) | [Built the baseline training and evaluation pipelines](https://github.com/ovitortadeu/credit-scoring-drift-mlops/pull/3) and documented the results. |
| [Customer churn prediction](https://github.com/uDanielBispo/churn-prediction-mlp) | [Mapped the model workflow](https://github.com/uDanielBispo/churn-prediction-mlp/pull/24) and [documented how to run the project](https://github.com/uDanielBispo/churn-prediction-mlp/pull/22). |

**Analytics tools** · SQL, PostgreSQL, Power BI, Excel and Power Query
