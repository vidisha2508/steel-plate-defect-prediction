#  Steel Plate Defect Prediction

A Machine Learning project developed for the Kaggle competition:

**Mission: Repair**

The goal of this project is to predict the probability of different defect categories occurring on steel plates using multi-label classification techniques.

---

# Objective

Predict probabilities for 7 steel defect categories:

- Pastry
- Z_Scratch
- K_Scatch
- Stains
- Dirtiness
- Bumps
- Other_Faults

Each test sample requires probability predictions for all defect classes.

---

#  Evaluation Metric

The competition uses:

# ROC-AUC Score

The AUC score is calculated separately for each defect category and then averaged to produce the final leaderboard score.

Higher AUC = Better classification performance.

---

#  Machine Learning Workflow

This project includes:

- Data preprocessing
- Feature analysis
- Multi-label classification
- Model training
- Validation
- ROC-AUC evaluation
- Submission generation

---

#  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

#  Dataset Files

- `train.csv`
- `test.csv`
- `sample_submission.csv`

Competition Link:  
https://kaggle.com/competitions/spdp

---

#  Model

Example models explored:

- Random Forest
- XGBoost
- Logistic Regression
- Gradient Boosting

---

#  Output Format

Submission format:

```csv
id,Pastry,Z_Scratch,K_Scatch,Stains,Dirtiness,Bumps,Other_Faults
19219,0.5,0.5,0.5,0.5,0.5,0.5,0.5
```

---

#  How to Run

## Clone Repository

```bash
git clone https://github.com/your-username/steel-plate-defect-prediction.git
```

## Install Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Run Notebook

Open the notebook in Kaggle or Jupyter Notebook and run all cells.

---

#  Future Improvements

- Deep learning approaches
- Feature engineering
- Ensemble learning
- Better imbalance handling
- Advanced hyperparameter tuning

---

#  Team

This project was collaboratively developed by:

- Vidisha
- Vani

For the Kaggle competition:
**Mission: Repair**
