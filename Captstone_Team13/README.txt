STUDENT SUCCESS ANALYSIS — DATA SCIENCE CAPSTONE
================================================

PROJECT PURPOSE
---------------
Investigate factors associated with student dropout and remaining on track
to graduate, including financial circumstances, employment, academic
performance, attendance, stress, and student support. The two analyses are
combined in one Jupyter Notebook and provide evidence-informed considerations
for institutions and students; they do not establish causal effects.

DATA AND TARGETS
----------------
Input: data/student_dropout_risk_2026.csv
Expected observations: 100,000 students.

Part 1 — Student Dropout Analysis
  dropout = 1: student dropped out
  dropout = 0: student did not drop out

Part 2 — On Track to Graduate Analysis
  on_track_to_graduate = 1: semester 2 GPA >= 2.0 AND dropout == 0
  on_track_to_graduate = 0: semester 2 GPA < 2.0 OR dropout == 1

The second target is a project-specific proxy for graduation readiness,
NOT verified graduation or cumulative GPA eligibility. This is a mostly synthetic dataset with some natural observations, and calibrated to NCES 2023, UNESCO 2023, and OECD Education at a Glance benchmarks.

RECOMMENDED PROJECT STRUCTURE
-----------------------------
Capstone Real/
  
  README.txt
  requirements.txt
  data/
    student_dropout_risk_2026.csv
    clean.csv                              (generated)
  figures/                                 (generated charts)
    fig1_tuition_dropout.png
    fig2_attendance_dropout.png
    fig3_beeswarm.png
    fig4_waterfall_high_risk.png
    fig5_gpa_dropout.png
    fig_slide3_tuition.png
    work_hours_analysis.png
    income_work_analysis.png
    scholarship_income_analysis.png
    stress_graduation_analysis.png
    stress_mental_health_support.png
    logistic_regression_odds_ratios_updated.png
  results/                                 (generated)
    model_scores.csv
    driver_ranking.csv
    numbers.json
  src/
    Student Success Analysis.ipynb


SOFTWARE REQUIREMENTS
---------------------
Python 3 and Jupyter (VS Code with Jupyter support or JupyterLab/Notebook).
Required packages: pandas, numpy, matplotlib, seaborn, scikit-learn, shap,
and ipykernel. Listed in requirements.txt.

SETUP
-----
1. Open a terminal in the project root (Capstone_Team13/).
2. Install dependencies:
     python -m pip install -r requirements.txt
3. Verify the dataset exists at data/student_dropout_risk_2026.csv.
4. Open Student Success Analysis.ipynb and select the Python environment
   where the dependencies were installed.
5. Restart the notebook kernel and select Run All, top to bottom.

RUNNING NOTES
-------------
- Relative paths assume the working directory is the project root.
- The setup cell creates figures/ and results/ automatically if needed.
- Both analyses use the original dataset independently. Part 1 also creates
  data/clean.csv after removing person_id. No separate cleaning script is
  required.
- The setup accepts the alternate filename data/student_dropout.csv. If
  both filenames exist, confirm they refer to the intended dataset.
- Running the notebook regenerates the output files, replacing existing
  files of the same name.
- Random forest, gradient boosting, and SHAP calculations may take longer
  than the other notebook cells due to the size of the dataset.

PART 1 — STUDENT DROPOUT ANALYSIS
---------------------------------
- Removes person_id, checks missing values, and one-hot encodes categorical
  predictors with drop_first=True.
- Uses a stratified 75% training / 25% testing split (random_state=0).
- Compares a majority-class baseline, logistic regression, random forest
  (200 trees), and gradient boosting (300 trees, maximum depth 3).
- Evaluates models using accuracy, F1 score, and ROC-AUC.
- Refits gradient boosting on the full dataset for SHAP interpretation,
  ranking predictors by mean absolute SHAP value and generating beeswarm
  and individual high-risk student waterfall plots.
- Examines dropout rates by tuition status, part-time employment,
  attendance, first-semester GPA, and stress level.
- Saves six PNG charts to figures/ and exports model scores, feature
  rankings, and descriptive statistics to results/.

PART 2 — ON TRACK TO GRADUATE ANALYSIS
--------------------------------------
- Reloads the original dataset and constructs the graduation-readiness
  target defined above.
- Produces grouped summaries and visualizations for work hours, family
  income, scholarships, stress, and mental health support.
- Trains a logistic regression classifier using 17 selected predictors,
  excluding dropout and both semester GPA columns.
- Uses a stratified 80% training / 20% testing split (random_state=42).
- Preprocessing: numeric median imputation and standard scaling;
  categorical most-frequent imputation and one-hot encoding with
  drop='first' and handle_unknown='ignore'.
- Evaluates the model using accuracy, ROC-AUC, a classification report,
  and a confusion matrix.
- Examines adjusted odds ratios derived from logistic regression
  coefficients and saves six PNG charts to figures/.

REPORTED MODEL RESULTS
----------------------
Part 1 — Student Dropout Analysis
  Test set: 25,000 records.
  See results/model_scores.csv for accuracy, F1 score, and ROC-AUC for
  each model, and results/driver_ranking.csv for the SHAP feature rankings.
  The notebook also prints these results.

Part 2 — On Track to Graduate Analysis
  Test set: 20,000 records.
  Accuracy: 0.6008 (60.08%)
  ROC-AUC: 0.6317
  Confusion matrix, rows = actual [0,1], columns = predicted [0,1]:
   Confusion Matrix:
    [[8590 2601]
     [3754 5055]]


INTERPRETATION AND LIMITATIONS
------------------------------
- Statistical associations and SHAP feature contributions are not proof
  that changing a factor causes academic success or prevents dropout.
- SHAP rankings describe the gradient boosting model refitted on all data;
  they are not an independent test of predictive performance.
- The data does not directly record confirmed graduation. The on-track
  target is a proxy, and its model is only modestly predictive.
- Scholarship/support participation may reflect selection effects.
- Neither analysis should be used for individual student decisions without
  further validation, including subgroup fairness and uncertainty checks.

PROJECT CONTRIBUTORS / SOURCE
-----------------------------
Ryan Enoch, Stephen Handy, Katherine Sunday.

Dataset:
https://www.kaggle.com/datasets/mohankrishnathalla/student-academic-performance-and-dropout-risk