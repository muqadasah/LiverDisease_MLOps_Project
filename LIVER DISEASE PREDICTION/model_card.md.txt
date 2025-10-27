# Model Card — Liver Disease Classifier

## Model Details
- **Model Name:** Liver Disease Classifier
- **Version:** 1.0
- **Date:** 2025-10-27
- **Developed by:** Muqadasah
- **Contact:** muqadasah1@gmail.com

## Intended Use
- **Primary purpose:** Predict if a patient has liver disease based on clinical features.
- **Intended users:** Researchers, data scientists, students.
- **Out-of-scope uses:** Not for direct medical diagnosis.

## Training Data
- **Dataset:** Liver Disease Dataset
- **Total samples:** 550
- **Features used:** 9
- **Target variable:** Liver disease status (binary)

## Model Information
- **Algorithm:** RandomForestClassifier
- **Framework:** scikit-learn
- **Accuracy:** 78.3%

## Ethical & Governance Considerations
- The model is trained on limited data.
- Should not be used in real clinical environments.
- Must be retrained with verified medical data for actual deployment.

## Model Artifacts
- Trained Model: `Liver_Rf.pkl`
- Notebook: `LiverDisease_ML.ipynb`

## References
- scikit-learn documentation
