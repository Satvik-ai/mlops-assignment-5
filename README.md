# 🌸 Iris Classification ML Project with DVC, MLflow, and Feast

This project demonstrates a **production-grade machine learning pipeline** that integrates:

- 📦 **DVC** for data versioning   
- 📊 **MLflow** for experiment tracking and model registry  
- 🧩 **Feast** for feature management and serving  

The repository showcases how modern ML systems manage **data, features, experiments, and models** in a reproducible and scalable workflow.

---

## 🎯 Assignment Objective

- Integrate **MLflow** into the Iris ML pipeline  
- Log experiment parameters, metrics, and models  
- Compare experiments using MLflow UI visualizations  
- Remove model artifact tracking from DVC  
- Fetch latest/best model from **MLflow Model Registry** during evaluation  
- Maintain reproducibility across data, features, and experiments  

---

## 🗂️ Repository Structure

```
├── Iris_Classification_ML_Training_Pipeline_with_DVC_and_MLFlow.ipynb
├── inference.ipynb
├── feature_repo/
│ └── feature_store.yaml
└── README.md
```


---

## 📁 Files Description

### 1️⃣ Iris_Classification_ML_Training_Pipeline_with_DVC_and_MLFlow.ipynb

**Purpose:**  
Implements the complete training pipeline integrating DVC, Feast, and MLflow.

**Key Functions:**

- Uses **Git** for code versioning  
- Uses **DVC** for dataset versioning  
  - Dataset **v1** → original Iris dataset  
  - Dataset **v2** → scaled version of dataset  
- Uses **Feast** for feature management  
  - `iris_features_v1` from dataset v1  
  - `iris_features_v2` from dataset v2  
- Uses **MLflow** to:
  - Log parameters  
  - Track metrics  
  - Register models  
  - Enable experiment reproducibility  

---

### 2️⃣ feature_repo/feature_store.yaml

**Purpose:**  
Defines the configuration for the Feast feature store including:

- Offline store configuration  
- Online store setup  
- Registry path  
- Provider settings  

---

### 3️⃣ inference.ipynb

**Purpose:**  
Runs predictions using the latest registered model.

**Key Functions:**

- Loads latest or best model from **MLflow Model Registry**  
- Fetches latest features from Feast online store:
  - `iris_features_v1`
  - `iris_features_v2`  
- Runs inference for given entity IDs  
- Displays predictions  

---

## ⚙️ Tech Stack

- Python  
- Scikit-learn  
- DVC (Data Version Control)  
- MLflow  
- Feast Feature Store  
- Git & GitHub   
- Pandas / NumPy  

---

## 🔄 Pipeline Workflow

1️⃣ Dataset versioned with **DVC**  
2️⃣ Features defined and served via **Feast**  
3️⃣ Model trained and tracked in **MLflow**  
4️⃣ Best model registered in MLflow registry  
5️⃣ Inference fetches model + features dynamically

---

## 🎥 Video Presentation  
[▶️ Click Here](https://drive.google.com/file/d/1NyJDI8KCKTMOnO9PiZbo3nE5xaDWHlMZ/view?usp=drive_link)
