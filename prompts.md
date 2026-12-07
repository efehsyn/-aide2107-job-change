# AI Use Log

AI tools were used as supporting tools during the project. The team selected the dataset, reviewed the generated work, made project decisions, and checked the results.

## 1. Data Preparation – Tasks 1 and 2 (2026-12-01)

**Tool:** Claude (Anthropic)

**Prompt:** Asked the AI to help start the project using the selected HR Analytics dataset and the assignment description.

**What the AI gave:** A repository structure and the first two notebooks for extracting, profiling, cleaning, and preparing the data, together with data quality checks and an ETL/ELT description.

**What we changed:** The team selected the dataset. After reviewing the notebooks against the assignment requirements, we requested and applied corrections concerning the copied `sample_submission.csv`, the explanation of joined files, and the duplicate-handling log.

**How we checked it:** We compared the downloaded Kaggle files with the raw copies using MD5 checksums and reviewed the differences and row counts between the raw and staging data.

## 2. Model Development – Task 3 (2026-12-01)

**Tool:** Claude (Anthropic)

**Prompt:** Asked the AI to develop the model notebook for Task 3.

**What the AI gave:** A machine learning workflow with a train-test split, preprocessing pipeline, baseline classifier, Random Forest model, cross-validation, evaluation metrics, confusion matrices, and saved model outputs.

**What we changed:** No code changes were made by the team. We requested additional explanations of the machine learning workflow and its main concepts to understand the implementation.

**How we checked it:** We checked the train/test row counts, confirmed that no rows were lost during the split, and verified that the confusion matrix totals matched the test set size.

## 3. Explainability – Task 4 (2026-12-01)

**Tool:** Claude (Anthropic)

**Prompt:** Asked the AI to complete the explainability task based on the assignment instructions.

**What the AI gave:** A notebook using permutation importance and SHAP, comparisons of feature rankings, selected prediction examples, and written interpretation.

**What we changed:** We requested clearer, more natural explanations of the results and simpler descriptions of the methods. No code changes were made by the team.

**How we checked it:** We checked the SHAP contribution calculations and asked the AI to compare the written interpretation with the underlying data.

## 4. Ethics, Privacy and Security – Task 5 (2026-12-02)

**Tool:** Claude (Anthropic)

**Prompt:** Asked the AI to complete the ethics, privacy, and security task based on the assignment instructions.

**What the AI gave:** Analysis and supporting files covering fairness, k-anonymity, anonymisation, model retraining, and privacy-related documentation.

**What we changed:** We requested clearer explanations of k-anonymity, small groups, and the use of the `Other` category. The AI also corrected an issue found in its initial code that had incorrectly excluded rows.

**How we checked it:** We checked the number of removed rows against the groups below the required size and reviewed the generated CSV files.

## 5. Learning and Understanding the Methods (2026-12-01 to 2026-12-02)

**Tool:** Claude (Anthropic)

**Prompt:** Asked for plain-language explanations of the model development, explainability, and anonymisation methods used in the project.

**What the AI gave:** Step-by-step explanations and small illustrative examples to help us understand the methods and prepare for the presentation.

**What we changed:** No project code or data was changed as part of these explanation requests.

**How we checked it:** We used the explanations to revisit the relevant notebooks and concepts and checked them against the project outputs.

## 6. Final Review and Documentation (2026-12-02 to 2026-12-05)

**Tool:** Claude (Anthropic)

**Prompt:** Asked the AI to review the completed project against the assignment, help prepare the report and project guide, inspect the saved model, and prepare the datasheet and model card using standard structures.

**What the AI gave:** A final assignment review, notebook corrections and execution checks, a report draft, a project guide, an explanation of the saved model, and revised datasheet and model card documents.

**What we changed:** We added the team members' information and chose to use standard datasheet and model card structures because the course templates were not available. We retained the notebook naming convention to match the assignment task title.

**How we checked it:** We re-ran the notebooks, compared report figures with the generated CSV files, checked the saved model file against our copy using MD5, and tested notebook execution in Colab.
