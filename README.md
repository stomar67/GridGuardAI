# ⚡ VoltGuard

### Machine Learning-Based Electricity Theft Detection System

VoltGuard is a machine learning-based application designed to identify **suspicious electricity consumption patterns** and predict whether a household is likely to be associated with electricity theft.

The system uses a **Random Forest Classifier** trained on synthetic household electricity consumption data and provides predictions through an interactive **Streamlit dashboard**. It analyzes consumption patterns and behavioral indicators to classify consumers as **Normal** or **Suspicious**, helping identify cases that may require further investigation.

---

## 🚀 Features

* **Real-Time Prediction** — Instantly classifies households as Normal or Suspicious consumers.
* **Interactive Dashboard** — Provides a user-friendly Streamlit interface for entering household and consumption information.
* **Prediction Confidence** — Displays probability scores associated with Normal and Suspicious predictions.
* **Consumption Analysis** — Evaluates electricity consumption patterns and behavioral indicators.
* **Performance Metrics** — Displays Accuracy, Precision, Recall, and F1-Score of the trained model.
* **Detailed Input Summary** — Presents submitted household information and prediction results in an understandable format.
* **Model Transparency** — Provides information about the dataset, model architecture, features, and evaluation metrics.

---

## 🧠 How VoltGuard Works

VoltGuard analyzes household electricity consumption and behavioral characteristics through a trained machine learning model.

```text
Household & Consumption Data
            │
            ▼
      Input Features
            │
            ▼
   Random Forest Classifier
            │
            ▼
   Prediction Probability
            │
            ▼
   ┌─────────────────────┐
   │                     │
   ▼                     ▼
Normal Consumer    Suspicious Consumer
(Class 0)              (Class 1)
                             │
                             ▼
                   Further Investigation
```

The prediction is intended to **identify potentially suspicious consumption patterns**, rather than serve as definitive evidence of electricity theft.

---

## 🛠️ Tech Stack

| Component              | Technology               |
| ---------------------- | ------------------------ |
| Programming Language   | Python                   |
| Machine Learning       | Scikit-learn             |
| ML Model               | Random Forest Classifier |
| Data Processing        | Pandas, NumPy            |
| Web Application        | Streamlit                |
| Development & Analysis | Jupyter Notebook         |
| Model Storage          | Pickle                   |

---

## 📂 Project Structure

```text
VoltGuard/
│
├── app.py
├── README.md
│
├── Dataset/
│   ├── electricity_theft_data.csv
│   └── household_power_consumption.txt
│
├── Notebook/
│   ├── Synthesis_data.ipynb
│   ├── real_data_analysis.ipynb
│   └── synthetic_data_analysis.ipynb
│
└── Pickle File/
    └── random_forest_model.pkl
```

---

## 📊 Dataset Information

The machine learning model is trained using a **synthetic electricity consumption dataset** representing different household usage patterns.

| Dataset Property     |            Value |
| -------------------- | ---------------: |
| Total Samples        | 1,200 households |
| Normal Consumers     |        900 (75%) |
| Suspicious Consumers |        300 (25%) |
| Input Features       |                9 |
| Dataset Type         |        Synthetic |
| Training Data        |              70% |
| Testing Data         |              30% |

### Additional Dataset

The project also contains analysis based on a real-world household electricity consumption dataset.

The file:

```text
household_power_consumption.txt
```

is not included in the repository because of its size.

It can be downloaded from the **Individual Household Electric Power Consumption Dataset** available on Kaggle:

https://www.kaggle.com/datasets/uciml/electric-power-consumption-data-set

After downloading the dataset, place the file inside:

```text
Dataset/
```

to use it with the corresponding analysis notebook.

---

## 🔍 Input Features

VoltGuard uses **9 input features** for prediction:

| Feature              | Type        | Description                                            |
| -------------------- | ----------- | ------------------------------------------------------ |
| House Size           | Categorical | Size of household — small, medium, or large            |
| Number of Appliances | Numerical   | Number of electrical appliances                        |
| Avg Monthly Units    | Numerical   | Average monthly electricity consumption in kWh         |
| Max Monthly Units    | Numerical   | Maximum recorded electricity consumption               |
| Min Monthly Units    | Numerical   | Minimum recorded electricity consumption               |
| Seasonal Variation   | Numerical   | Variation in electricity usage across seasons          |
| Sudden Drop          | Binary      | Indicates sudden decreases in consumption              |
| Meter Reading Gap    | Categorical | Meter reading irregularity severity from 0–3           |
| Bill Paid on Time    | Binary      | Indicates whether electricity bills are paid regularly |

---

## 🤖 Machine Learning Model

### Random Forest Classifier

VoltGuard uses a **Random Forest Classifier** for electricity theft prediction.

### Model Configuration

| Parameter            | Value                    |
| -------------------- | ------------------------ |
| Algorithm            | Random Forest Classifier |
| Number of Estimators | 100                      |
| Criterion            | Gini                     |
| Max Features         | Auto                     |
| Train/Test Split     | 70% / 30%                |
| Random State         | 42                       |

During model development, **Logistic Regression and Random Forest** were analyzed, with Random Forest used as the final trained model.

---

## 📈 Model Performance

The trained Random Forest model achieved the following results:

| Metric       |      Score |
| ------------ | ---------: |
| **Accuracy** | **95.67%** |
| Precision    |     94.23% |
| Recall       |     92.45% |
| F1-Score     |     93.33% |

> **Note:** These results are obtained using the synthetic dataset used for model training and evaluation. Performance on real-world electricity consumption data may differ.

---

## ⚠️ Key Indicators of Suspicious Consumption

VoltGuard analyzes multiple indicators that may represent unusual electricity consumption behavior, including:

* Lower recorded consumption than expected for the household size
* Sudden drops in electricity usage across consecutive periods
* Significant variation between maximum and minimum consumption
* Meter reading gaps or irregularities
* Irregular or delayed bill payments
* Consumption patterns inconsistent with similar household profiles
* Multiple suspicious indicators occurring simultaneously

The presence of these indicators does **not automatically confirm electricity theft**. They are used by the model to identify potentially suspicious consumption profiles.

---

## 💡 Why Random Forest?

Random Forest was selected for VoltGuard because of its ability to work effectively with multiple household and consumption-related features.

### Advantages

1. **High Precision**
   Helps reduce false-positive predictions when identifying suspicious consumers.

2. **Non-Linear Pattern Detection**
   Captures complex relationships between electricity consumption and behavioral indicators.

3. **Noise Tolerance**
   Performs effectively when input data contains variations or noise.

4. **Feature Importance**
   Makes it possible to analyze which features contribute most strongly to predictions.

5. **Generalization**
   Provides good predictive performance on unseen samples compared with simpler models.

---

## 🖥️ Using VoltGuard

### 1. Prediction Tab

Open the application and enter the required household information through the sidebar.

Available inputs include:

* House Size
* Number of Appliances
* Average Monthly Units
* Maximum Monthly Units
* Minimum Monthly Units
* Seasonal Variation
* Sudden Drop
* Meter Reading Gap
* Bill Paid on Time

Click:

```text
🔍 Predict
```

VoltGuard will display:

* Consumer classification
* Prediction confidence
* Normal consumer probability
* Suspicious consumer probability
* Prediction visualization
* Input summary

---

### 2. Model Info Tab

The **Model Info** section provides details about:

* Dataset statistics and class distribution
* Model configuration
* Accuracy, Precision, Recall, and F1-Score
* All 9 model input features
* Key electricity theft indicators
* Random Forest model selection
* Model limitations and disclaimer

---

## 🔎 Understanding the Prediction

### ✅ Normal Consumer — Class 0

A Normal prediction indicates:

* Low predicted probability of electricity theft
* Consumption patterns consistent with expected behavior
* No significant combination of suspicious indicators

### ⚠️ Suspicious Consumer — Class 1

A Suspicious prediction indicates:

* Higher probability of electricity theft-related indicators
* Unusual electricity consumption patterns
* Presence of multiple behavioral or consumption-related warning signs

**Recommended Action:** The household may be considered for further investigation or audit.

---

## 📁 Files Description

### `app.py`

Main Streamlit application responsible for:

* User input collection
* Model loading
* Prediction and inference
* Probability calculation
* Results visualization
* Model information display

---

### `Notebook/Synthesis_data.ipynb`

Generates the **synthetic electricity theft dataset** containing household characteristics, consumption patterns, and theft indicators.

---

### `Notebook/real_data_analysis.ipynb`

Used for exploratory analysis of the real-world household electricity consumption dataset.

---

### `Notebook/synthetic_data_analysis.ipynb`

Contains the complete machine learning workflow, including:

* Data preprocessing
* Exploratory Data Analysis
* Logistic Regression analysis
* Random Forest training
* Model evaluation and comparison
* Performance analysis
* Model serialization

---

### `Pickle File/random_forest_model.pkl`

Contains the serialized trained **Random Forest Classifier** used by the Streamlit application for predictions.

---

## ⚙️ Installation

### Prerequisites

Make sure the following are installed:

* Python 3.7 or higher
* pip package manager

### 1. Clone the Repository

```bash
git clone https://github.com/stomar67/VoltGuard.git
cd VoltGuard
```

### 2. Install Dependencies

```bash
pip install streamlit pandas numpy scikit-learn
```

If using a requirements file:

```bash
pip install -r requirements.txt
```

### 3. Run the Application

```bash
streamlit run app.py
```

The application will normally open at:

```text
http://localhost:8501
```

---

## 📦 Dependencies

VoltGuard uses the following major Python libraries:

* **Streamlit** — Interactive web application and dashboard
* **Pandas** — Data manipulation and analysis
* **NumPy** — Numerical operations
* **Scikit-learn** — Machine learning model development and evaluation

---

## 🔄 Project Workflow

```text
Synthetic Data Generation
          │
          ▼
Exploratory Data Analysis
          │
          ▼
Data Preprocessing
          │
          ▼
Machine Learning Models
          │
          ├── Logistic Regression
          │
          └── Random Forest
                    │
                    ▼
              Model Evaluation
                    │
                    ▼
             Random Forest Model
                    │
                    ▼
             Model Serialization
                    │
                    ▼
             Streamlit Dashboard
                    │
                    ▼
         Normal / Suspicious Prediction
```

---

## 🔮 Future Enhancements

* [ ] Integration with real-world electricity consumption data
* [ ] Model retraining using production data
* [ ] Feature importance visualization
* [ ] Batch prediction capability
* [ ] Export prediction results to CSV
* [ ] Model explainability using SHAP or LIME
* [ ] Historical consumption trend analysis
* [ ] Multi-region model comparison
* [ ] API endpoint for integration with external systems

---

## ⚠️ Important Disclaimer

VoltGuard is a **predictive machine learning tool designed for educational and research purposes**.

The system identifies suspicious electricity consumption patterns that may warrant further investigation.

* Predictions should **not** be considered absolute proof of electricity theft.
* Flagged cases should be validated by qualified officials through appropriate audit procedures.
* The machine learning model is trained using synthetic data.
* Real-world deployment would require training and validation using verified electricity consumption data.
* Appropriate legal and regulatory procedures should always be followed before taking any enforcement action.

---

## 🔧 Troubleshooting

### Model Loading Error

If the application displays an error while loading the model, verify that:

```text
Pickle File/random_forest_model.pkl
```

exists and that the model path inside `app.py` is correct.

### Port Already in Use

If Streamlit port `8501` is unavailable:

```bash
streamlit run app.py --server.port 8502
```

### Missing Dependencies

Reinstall the required libraries:

```bash
pip install --upgrade streamlit pandas numpy scikit-learn
```

---

## 📜 License

This project is provided for **educational and research purposes**.

---

## ⚡ VoltGuard

**Machine Learning-Based Electricity Theft Detection System**

Built using **Python • Scikit-learn • Random Forest • Pandas • NumPy • Streamlit**

---

**Version:** 1.0
**Last Updated:** February 2026
