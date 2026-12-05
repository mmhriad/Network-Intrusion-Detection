# Network Intrusion Detection System (NIDS) Research

A comprehensive machine learning and deep learning research project for **Network Intrusion Detection** using network flow features. This study evaluates and compares classical Machine Learning (ML) models and Deep Learning (DL) architectures on both **Unbalanced** and **SMOTE-balanced** datasets.

## 📊 Dataset & Preprocessing

- **Dataset Size:** 3,000,000 rows × 10 columns (9 network flow features + binary `Label` target)
- **Features:** `L4_DST_PORT`, `PROTOCOL`, `L7_PROTO`, `IN_BYTES`, `OUT_BYTES`, `IN_PKTS`, `OUT_PKTS`, etc.
- **Data Quality:** Verified zero missing values across all features.
- **Scaling:** `RobustScaler` applied to handle outliers in network traffic.
- **Class Imbalance Handling:** Evaluated both the original unbalanced distribution and **SMOTE** (Synthetic Minority Over-sampling Technique) balanced training data.

### Feature Correlation Matrix
![Feature Correlation Matrix](images/graph_1_cell_5.png)

### Class Distribution (Before & After SMOTE)
![Before and After SMOTE](images/graph_2_cell_9.png)

## 🤖 Models Evaluated

### Machine Learning (ML)
- **Random Forest**
- **XGBoost**
- **LightGBM**
- **CatBoost**

### Deep Learning (DL)
- **DNN** (Deep Neural Network)
- **CNN** (Convolutional Neural Network)
- **CNN + LSTM**
- **CNN + DNN**
- **CNN + LSTM + DNN**
- **LSTM + DNN**
- **Transformer + DNN**

## 📈 Key Results & Visualizations

### Machine Learning (Unbalanced)
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** | 0.9701 | 0.9721 | 0.7509 | 0.8473 | 0.9696 |
| **XGBoost** | 0.9718 | 0.9867 | 0.7556 | 0.8558 | 0.9688 |
| **LightGBM** | 0.9718 | 0.9863 | 0.7560 | 0.8559 | 0.9686 |
| **CatBoost** | 0.9718 | 0.9869 | 0.7555 | 0.8558 | 0.9655 |

![Unbalanced ML Confusion Matrices](images/graph_3_cell_14.png)

### Deep Learning (Unbalanced)
![Unbalanced DL Confusion Matrices](images/graph_6_cell_24.png)

### Overall Model Performance Leaderboard
![Overall Performance Leaderboard](images/graph_10_cell_28.png)

- **Top Overall Model (Average across Unbalanced + SMOTE):** **XGBoost** (Accuracy: `0.9564`, ROC-AUC: `0.9682`, Weighted Score: `0.8478`), followed closely by **LightGBM**.

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/mmhriad/Network-Intrusion-Detection.git
   cd Network-Intrusion-Detection
   ```
2. Open and run `NIDS.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab (GPU recommended for Deep Learning models).
