# Datasheet – HR Analytics: Job Change of Data Scientists

Structure based on *Datasheets for Datasets* (Gebru et al., 2021).

## 1. Motivation
- **Why was the dataset created?** A company that runs Big Data / Data Science courses wants to know which
  participants plan to look for a new job, to plan its courses and reduce hiring costs.
- **Who created it, and who funded it?** Published on Kaggle by the user `arashnic`. The company behind the
  data and any funding are not named.
- **Why do we use it?** For the AIDE2107 course project: to build and audit an end-to-end AI pipeline.

## 2. Composition
- **What does one row represent?** One course participant (a real person).
- **How many rows?** `aug_train.csv`: 19,158 rows × 14 columns, with target. `aug_test.csv`: 2,129 other
  people, without target. `sample_submission.csv`: a competition template, no real data.
- **Is it a sample?** Probably – it covers 123 cities, but how people were selected is not documented.
- **Label:** `target` – 1 = looking for a job change (24.9 %), 0 = not looking (75.1 %). How the label was
  obtained (survey answer? later behaviour?) is not documented.
- **Features:** city (coded, 123 values), city development index, gender, relevant experience, university
  enrolment, education level, major, years of experience, company size, company type, years since last job
  change, training hours.
- **Missing values:** 8 columns. Most in `company_type` (32 %), `company_size` (31 %) and `gender` (23.5 %).
  53 % of the rows have at least one missing value.
- **Errors and noise:** numbers stored as text (`"<1"`, `">20"`, `"never"`), a broken format (`"10/49"`), a
  misspelled column name (`relevent_experience`). No exact duplicates; 49 people share their profile with
  someone else.
- **Data about people / sensitive data:** yes. Gender and location of real people. IDs and cities are coded
  (pseudonymised), but 3,201 people (17 %) are unique by city + gender + experience + education (k = 1).
  No special categories of personal data under KVKK Article 6.

## 3. Collection process
- Not documented: we do not know how, when or in which country the data was collected, or whether the
  participants agreed to its publication.
- The file names start with `aug_`, which may mean "augmented". If so, some rows could be synthetic or
  modified. We cannot check this.

## 4. Preprocessing, cleaning and labelling
- Done by us in `notebooks/02_transform_load.ipynb`, logged in `docs/row_log.csv`: text → numbers for
  `experience` and `last_new_job`, fix of `"10/49"`, `"Unknown"` for missing categories, missing numbers left
  for median imputation after the train/test split. No rows removed.
- The raw files are kept unchanged in `data/raw/` (MD5 checked).
- A generalised version with k = 5 (110 rows removed) is in `data/curated/candidates_anonymised_k5.csv`
  (notebook 05).

## 5. Uses
- **Suitable:** teaching; research on prediction, explainability, fairness and privacy methods.
- **Not suitable:** decisions about real people (hiring, training budget, promotion). The population, time and
  place are unknown, and models trained on it make very different errors in different regions.

## 6. Distribution
- Public on Kaggle, licence **CC0: Public Domain** – free to use, also for academic work.

## 7. Maintenance
- No updates since the original upload (files dated December 2020); no known maintainer.
- Our copy can be checked against the original with the MD5 checksums printed in notebook 01.
