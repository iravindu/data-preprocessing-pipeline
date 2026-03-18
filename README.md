# 🚀 Categorical Feature Preprocessing Pipeline

## 📌 Overview

This project demonstrates a scalable and production-ready pipeline for handling categorical features in machine learning models. It focuses on real-world challenges such as high-cardinality features, missing values, and unseen categories.

---

## 📊 Dataset

* Adult Income Dataset (UCI Machine Learning Repository)

---

## ⚙️ Features

* Automatic detection of categorical vs numerical features
* Handling missing values
* Encoding strategies:

  * One-hot encoding (low cardinality)
  * Frequency encoding (medium cardinality)
  * Target encoding (high cardinality)
* Handling unseen categories during inference
* Memory optimization using categorical dtypes

---

## 🏗️ Project Structure

```bash
categorical-pipeline/
│
├── data/
├── notebooks/
├── src/
├── README.md
├── requirements.txt
```

---

## 🛠️ Tech Stack

* Python
* Pandas
* Scikit-learn

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
python src/preprocessing.py
```

---

## 🎯 Objective

To build a reusable and efficient preprocessing pipeline that can be integrated into production ML workflows.

---

## 📈 Future Improvements

* Add model training pipeline
* Integrate with FastAPI
* Add Streamlit UI for visualization

---

## 👤 Author

Ravindu
