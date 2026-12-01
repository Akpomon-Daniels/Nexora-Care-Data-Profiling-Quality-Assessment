Nexora Care | Task 3: Data Profiling & Quality Assessment

Author: Daniel Ofure Akpomon-Daniels

Programme: Amdari Data Science Work Experience | Week 3

Project overview

Nexora Care is exploring machine learning to support the prioritisation of incoming telemedicine requests. The wider project aims to classify requests into four clinical urgency levels: Low, Moderate, High and Critical.

Task 3 builds on the data integration completed in Task 2. Its purpose is to understand the structure, completeness and reliability of the integrated dataset before cleaning, feature engineering or model training. The original data remain unchanged during profiling.
Objectives
- Inspect dataset dimensions, stored data types and logical feature types.
- Generate numerical descriptive statistics and assess missingness.
- Investigate duplicate records, repeated identifiers and categorical inconsistencies.
- Review numerical validity, vital signs and potential outliers using the interquartile range (IQR).
- Examine clinical urgency distribution and descriptive relationships with patient intake features.
- Identify post-assessment information that could introduce data leakage.
- Export quality assessment reports to support subsequent analysis.
Tools and technologies
Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn
Dataset and integration
The notebook loads the two original CSV files and recreates the validated one-to-one inner join on request_id.
Dataset	Rows	Columns
Patient intake	15,085	23
Triage assessments	14,809	8
Integrated dataset	14,809	30


There are 276 unmatched intake requests and no unmatched assessments. The integration retains approximately 98.17% of intake requests.
Key findings
Clinical urgency distribution
Urgency	Count	Percentage
Low	5,210	35.18%
Moderate	4,813	32.50%
High	3,427	23.14%
Critical	1,359	9.18%


Critical cases are the least represented class. This motivates careful evaluation of minority-class recall, macro F1-score, balanced accuracy and under-triage errors in later modelling.
Missing data and duplicates
- Assessment notes have the highest missing count (1,065; 7.19%).
- Systolic and diastolic blood pressure each have 989 missing values (6.68%).
- Oxygen saturation has 937 missing values (6.33%).
- No column exceeds the provisional 30% missingness review threshold.
- No duplicate request IDs or full duplicate rows were identified. Repeated patient IDs are not necessarily errors and should be considered when designing patient-grouped train/test splits.
Missing vital signs must not be interpreted as normal measurements.
Outlier screening
Feature	IQR-flagged observations
Symptom duration	1,410
Body temperature	625
Oxygen saturation	619
Systolic blood pressure	330
Respiratory rate	267
Heart rate	261
Diastolic blood pressure	171


These are statistical flags, not confirmed clinical errors. Measurement units and unusual observations require further investigation before any treatment or removal.
Data leakage prevention
The target is clinical_urgency. Assessment-source columns such as assessment_id, assessor_id, assessment_notes, escalation_required, assessment_timestamp and triage_protocol must not be used as predictors at initial patient submission. Request and patient identifiers are also excluded from predictive features. Patient identifiers may be retained privately for grouped splitting. Intake features must be verified as available at prediction time.
Repository structure
Nexora-Care-Triage-Prioritization/
├── README.md
├── 02_Data_Ingestion_and_Integration.ipynb
├── 03_Data_Profiling_and_Quality_Assessment.ipynb
├── data/
│   └── raw/                         # Private, local files only
│       ├── patient_intake.csv
│       └── triage_assessments.csv
└── reports/                         # Generated locally
    ├── nexora_data_quality_report.csv
    ├── nexora_outlier_report.csv
    └── nexora_leakage_audit.csv
How to run
1. Install the dependencies:
   python -m pip install jupyter pandas numpy matplotlib seaborn
2. Place authorised copies of the two source CSV files in the repository root or data/raw/. The notebook accepts the original filenames with the (1) suffix as well.
3. Start Jupyter from the repository root:
   jupyter notebook
4. Open 03_Data_Profiling_and_Quality_Assessment.ipynb and run all cells in order.
The notebook generates descriptive tables, missingness charts, vital-sign histograms and box plots, urgency comparisons and three CSV reports in reports/.
Learning outcomes
This task helped me understand why it is important to examine data quality before making changes or developing a machine learning model. Investigating missing measurements, repeated patients and differences between urgency categories gave me a clearer picture of the challenges that may arise during modelling. I also learned how to distinguish information available at patient submission from information generated after assessment, which is particularly important for avoiding data leakage.
Next steps
Task 4 will explore patient demographics, symptoms, red flags, comorbidities and vital signs in greater detail through exploratory data analysis and statistical hypothesis testing. Subsequent work will address preprocessing, model comparison and MLflow experiment tracking. Target-informed feature selection should be performed on training data only.
Privacy and clinical safety
Do not publish patient-level data, identifiers, clinical notes or confidential notebook outputs. Keep raw data and generated reports private unless publication is explicitly authorised; clear notebook outputs before committing. This project is experimental decision support and is not a clinically validated triage system. It does not replace qualified healthcare professionals or make autonomous clinical decisions.
