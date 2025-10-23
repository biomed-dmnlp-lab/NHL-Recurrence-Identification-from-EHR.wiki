<h1>Guide to understanding code in the project</h1>

<h2> Table of Contents </h2>

- [🔴**Note**](#note)
- [**EDA and Data Processing Notebooks**](#eda-and-data-processing-notebooks)
  - [EDA.ipynb](#edaipynb)
  - [ClinicalNotesSentenceSplitter.ipynb](#clinicalnotessentencesplitteripynb)
- [**ML and LLM Pipleine(s) Code**](#ml-and-llm-pipleines-code)
- [**Final Pipeline**](#final-pipeline)





## 🔴<code style="color : red">**Note**</code>
1. All the "requirements.txt"(python environment required to run code) to the notebooks or .py file are found in their respective folders.
2. Because of the sensitive nature of the datasets involved datasources are not included in the repo.
3. The type(s) of clinical notes that will be considered for modeling is filtered in EDA.ipynb

## <code style="color : Orange">**EDA and Data Processing Notebooks**</code> 

### <code style="color : Yellow">EDA.ipynb</code>

**This notebook is initial step to running the project.**

This notebook contains exploratory data anlysis, pre-processing, cleaning and intial datasets creation for machine learning(tabular) and llm (clinical) used in ML and LLM Pipline(s) code.


**Input files required**:

The project uses data from virtual data warehouse(vdw) which is converted to csv files. Below, you can find the file names and column names.

Data files:
1. selected_cohort_send_with_flt.csv
2. vdw_demos.csv 
3. vdw_dx.csv 
4. vdw_encounters.csv 
5. vdw_labs.csv 
6. vdw_meds_v2.csv 
7. vdw_px.csv 
8. all_notes_hfhs.csv

Data Dictionary can be found be in [Data Dictionary](../../docs/AIM2_Dictionary)

selected_cohort_send_with_flt.csv: This file contains information regarding patient id and data windows.

Column names in this file:  
1. patient	
2. Record_ID	
3. NHL	(NHL type: FL/DLBCL)
4. dx_date	(Initial diagnosis date)
5. startdate1	(Start date of window)
6. enddate1	(End date of window)
7. recur	(Heuristic/rule-based approach label: Yes/No)
8. Abstractor_recur_dt	(Ground Truth)
9. date_1st_finish (End of first line of treatment date)

**Output files**:
1. <code style="color : Green">NHL_modeling_dataset_only_tabular_WITH_CPT_v2_with_flt_date_meds_ATC.parquet</code>(Tabular machine Learning)
2. <code style="color : Green">NHL_modeling_dataset_only_tabular_WITH_CPT_v2_with_flt_date_meds_ATC.parquet</code>(Tabular machine Learning)
3. <code style="color : Green">nhl_data_clinical_notes_only_all_note_types_with_cli_dates.pkl</code> (Only Clinical notes for LLM RAG appraoch)

**Tabular ML Features**:
1. Medications (Categorical: ATC level or Active Ingrident; One hot encoded)
2. Lab results (Numerical + Categorical)
3. Diagnoses Codes (Categorical: PheWas; One-hot encoded)
4. Procedure Codes (One-hot encoded)

**LLM RAG Dataset**:
1. Clinical Notes (all_notes_hfhs.csv)


### <code style="color : Yellow">ClinicalNotesSentenceSplitter.ipynb</code>

**This notebook takes output from "EDA.ipynb" as input to create input for "RAG Notebook" in [ML and LLM Pipleine(s) Code](#ml-and-llm-pipleines-code)**

This notebook contains code for converting clinical notes associated with certain data window for a given patient into individual sentences(chunking). 

**Model used**: sentence_detector_dl_healthcare (https://nlp.johnsnowlabs.com/2020/09/13/sentence_detector_dl_healthcare_en.html)

**Input file required**:

1. nhl_data_clinical_notes_only_all_note_types_with_cli_dates.pkl

**Output file**: 
1. <code style="color : Green">nhl_data_clinical_notes_only_all_note_types.pkl</code>
  

## <code style="color : Orange">**ML and LLM Pipleine(s) Code**</code>

This folder contains two notebooks:
1. Tabular Machine learning
2. LLM RAG Approach
3. Tabular + Text Approach (Waiting for instance)
   



## <code style="color : Orange">**Final Pipeline**</code>

The .py file contains code for end to end pipeline i.e code to obtain recurrent patient ids along with data window and clinical notes used for making decision using RAG pipeline(the best approach so far).

**Input data requirements**:

**The pipleine has two modes**:
1. "Evaluate" (To evaluate approach by obtaining metrics) 
2. "Deploy" (No metrics calculated)


**Output format**: json format.
```json
{
  "Patient ID": xxx,
  "Model Output": "Yes/No",
  "Clinical Notes used as evidence": list of clinical notes,
  "Ground Truth Recurrence": "Yes/No " #(This is not present in Deploy mode)
}
```