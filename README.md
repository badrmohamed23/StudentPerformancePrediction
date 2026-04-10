# 🎓 Student Performance Prediction (ML)

This project uses machine learning classifiers to analyze which factors have the biggest impact on students' grades, based on a real CSV dataset. 📊🤖

The goal is to help understand how study habits, attendance, participation, and other features relate to academic performance.

---

## ✨ Key Features

- 📁 Uses a CSV dataset containing students from different nationalities and grade levels
- 📚 Considers multiple factors such as:
	- Number of hands raised
	- Number of attendances
	- Number of hours studied
	- And other engagement / behavior metrics
- 🤖 Trains and compares multiple machine learning classifiers
- 📈 Evaluates which factors most strongly affect student marks
- 🧠 Includes visualizations like confusion matrices, heatmaps, and charts

---

## 🧬 Dataset

- File: `AI-Data.csv`
- Contains:
	- Student demographics (e.g., nationality, grade level)
	- Behavioral and study-related features (attendance, participation, etc.)
	- Target variable related to student grades / performance

The dataset is loaded and processed inside the main project script.

---

## 🛠 Tech Stack

- Python 🐍
- Popular ML & data libraries (see `requirements.txt`), such as:
	- `pandas` for data loading and manipulation
	- `scikit-learn` for machine learning models and evaluation
	- `matplotlib` / `seaborn` for visualizations

---

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Make sure you have Python installed.
3. Install dependencies:

	 ```bash
	 pip install -r requirements.txt
	 ```

4. Run the main script:

	 ```bash
	 python Project.py
	 ```

This will load the dataset, train the models, and display evaluation results and visualizations.

---

## 📊 Models & Evaluation

The project experiments with multiple classifiers (and possibly other ML models) to find which one best predicts student performance. Evaluation may include:

- Accuracy and other metrics
- Confusion matrices
- Feature importance / factor analysis

Visual aids such as graphs, confusion matrices, heatmaps, and other plots are generated to better understand model behavior and data patterns. 🎨

---

## 📂 Project Structure

- `Project.py` – Main Python script that loads data, trains models, and generates visualizations
- `AI-Data.csv` – Dataset used for training and evaluation
- `requirements.txt` – Python dependencies
- `README.md` – Project documentation (this file)

---

## 🚧 Possible Future Improvements

- Try additional models (e.g., ensemble methods, tuning hyperparameters)
- Add train/test split controls and cross-validation
- Build a simple UI or web app for interactive predictions
- Explore fairness / bias analysis across different student groups

---

If you have suggestions or improvements, feel free to extend the project and experiment with new models or features. 💡
