# Detection of Anomalous API Activity and IAM Misconfigurations in AWS

A machine learning project for detecting cloud security threats in AWS CloudTrail logs using five classifiers trained on real-world audit data, with a focus on avoiding data leakage and realistic evaluation under severe class imbalance.

## Overview

Cloud misconfigurations are one of the most common security challenges in cloud environments. This project automates the detection of anomalous API activity and IAM misconfigurations in AWS CloudTrail logs using five machine learning classifiers, achieving a best ROC-AUC of **0.9896** with Gradient Boosting.

## Dataset

- **Source:** [AWS CloudTrail Misconfiguration Detection Dataset](https://ieee-dataport.org/documents/misconfiguration-detection-dataset-cloud-iam-and-apis) (IEEE DataPort, 2025)
- **Size:** 10,404 log entries, 35 raw fields per event
- **Class imbalance:** ~5.42% misconfiguration events (1:17 ratio)

> The dataset CSV is included in this repo for reproducibility. It is sourced from IEEE DataPort and is used here for academic purposes only.

## Project Structure

```
aws-cloudtrail-anomaly-detection/
│
├── data/
│   └── cloudtrail_dataset.csv       # Raw dataset
│
├── notebooks/
│   └── anomaly_detection.ipynb      # Main analysis notebook
│
├── report/
│   └── cloudreport.pdf              # Full project report
│
├── .gitignore
├── requirements.txt
└── README.md
```

## Methodology

### 1. Data Preprocessing
- Started with 35 raw CloudTrail fields
- Removed 9 columns that cause **data leakage** (e.g., `errorMessage`, `responseElements`, `additionalEventData`) — fields only available *after* the API response
- Retained **13 generalizable features** available *before* the API call completes

### 2. Feature Engineering

| Feature Group | Features |
|---|---|
| Identity | `is_root`, `is_aws_service`, `is_assumed_role` |
| Network | `is_aws_internal_source` |
| Call Type | `is_read_only`, `is_management_event`, `event_version` |
| Action | `event_verb`, `service_category` |
| Temporal | `hour`, `day_of_week`, `is_business_hours`, `is_weekend` |

- Categorical features encoded with Label Encoding
- Logistic Regression and SVM features standardized with `StandardScaler` (fit on training set only)

### 3. Handling Class Imbalance
- Applied **SMOTE** oversampling — on the **training set only**
- Test set kept unchanged for realistic evaluation

### 4. Models Trained
- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- SVM

## Results

| Model | ROC-AUC | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Logistic Regression | 0.8601 | 0.213 | 0.912 | 0.345 |
| Decision Tree | 0.9856 | 0.556 | 0.929 | 0.695 |
| Random Forest | 0.9893 | 0.553 | 0.920 | 0.691 |
| **Gradient Boosting** | **0.9896** | **0.947** | 0.619 | 0.687 |
| SVM | 0.9534 | 0.486 | 0.912 | 0.634 |

**Key takeaways:**
- **Gradient Boosting** achieves the highest AUC and precision — best choice when false alarms are costly
- **Random Forest / Decision Tree** achieve the highest recall (~0.93) — better when missing a misconfiguration is risky
- All models had a cross-validation vs. test AUC gap of < 0.03, indicating no significant overfitting

## Why Not Just Pick the Highest AUC?

ROC-AUC tells you how well a model ranks misconfigurations over normal events — but it doesn't tell you what happens when you actually deploy it. In a security context, two costs matter:

- **Missing a real misconfiguration** (false negative) — a threat goes undetected
- **Flagging a normal event as a threat** (false positive) — security teams waste time investigating noise

Gradient Boosting has the highest AUC (0.9896) and the highest precision (0.947), meaning nearly every alert it raises is a real threat. However its recall is only 0.619 — it misses about 38% of actual misconfigurations. In a high-stakes environment where every undetected threat is dangerous, that is a significant risk.

Random Forest, on the other hand, catches 92% of real misconfigurations (recall = 0.920) at the cost of more false alarms. For a security team that would rather investigate extra alerts than miss real threats, Random Forest is the more practical choice.

**The right model depends on the deployment context**, not just the leaderboard number. This tradeoff should always be discussed before choosing a model for production.

## Feature Importance

Feature importance analysis from the Gradient Boosting and Random Forest models reveals which signals are most predictive of misconfigurations. Temporal features (`hour`, `is_business_hours`) and identity features (`is_root`, `is_assumed_role`) consistently rank among the top contributors, suggesting that *who* makes a request and *when* are stronger indicators of anomalous behavior than the specific action performed.

>  See the full feature importance plots in the notebook under `notebooks/anomaly_detection.ipynb`

## Limitations

- Dataset covers a **single AWS account over 3 days** — generalization to other environments is not guaranteed
- All misconfiguration types are grouped under one binary label despite having different error patterns
- Future work: multi-class classification per error type, testing across multiple AWS accounts

## Authors
- Rayhana Belkhiria

## References

1. Arp et al. — *Dos and don'ts of machine learning in computer security*, USENIX Security 2022
2. Du et al. — *DeepLog: Anomaly detection and diagnosis from system logs*, ACM CCS 2017
3. IEEE DataPort — AWS CloudTrail Misconfiguration Detection Dataset, 2025
4. Rahman et al. — *NLP-based security misconfiguration detection in IaC*, IEEE TSC 2022
5. Wang et al. — *Improving cloud log analysis with synthetic data augmentation and SMOTE*, JNCA 2021
