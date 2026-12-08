# Visa Bulletin Analysis Project (2016 - 2026)

## Project Overview

Visa Bulletin Analysis Project  examines  U.S. family-sponsored Visa Bulletin data from October 2016 to September 2026. It focuses  on historical cutoff date movements, differences across visa categories and chargeability areas, and predicts next-month movements. 

## Requirements
- Python 3.13 (originally developed using Python 3.13.7)
- Jupyter Notebook or Visual Studio Code
- Required Python libraries:
  - pandas
  - numpy
  - matplotlib
  - pdfplumber
  - scipy
  - scikit-learn
  
## Repository Structure 

- `data/processed/` - Prepared datasets and external event data.
- `data/raw_pdfs/` - Original monthly Visa Bulletin PDFs organized by year
- `notebooks/` - Data extraction, preparation, statistical analysis, and predictive modeling.
- `outputs/` - Saved experimental results.

## Experimental Outputs

The prepared datasets and CSV files generated throughout the analysis are available in the `data/processed/` folder.

Figures generated for Question 1 are available in the `outputs/` folder. Other experimental results, including statistical tests, classification reports, and confusion matrices, can be found in their corresponding Jupyter Notebooks.

The final report includes the main experimental results, tables, figures, and findings for all three research questions.

## Data Preparation
The main datasets were extracted, cleaned, and prepared using the following notebooks:

 - `01_pdf_extraction_test.ipynb` – Testing PDF extraction methods.
 - `02_parse_visa_bulletins.ipynb` – Extracting data from the original Visa Bulletin PDFs.
 - `03_prepare_analysis_dataset.ipynb` – Data cleaning, transformation, and feature engineering.

Since the prepared CSV files are already available in data/processed/, running these notebooks is not required to reproduce the experimental results. However, the original PDF files are also provided in data/raw_pdfs/, organized by year, for those who wish to reproduce the entire data preparation process.

## How to Run the Project

### Step 1: Clone the repository `Important`

```bash
git clone https://github.com/stak-k/visa-bulletin-project.git
cd visa-bulletin-project
```
Alternatively, download the repository as a ZIP file and extract it.

### Step 2: Install the required libraries
```bash
python -m pip install notebook pandas numpy matplotlib pdfplumber scipy scikit-learn
```
However, installation commands for the required Python libraries are also included in the notebooks. If Jupyter Notebook is already installed, this step can be skipped.

### Step 3: Open Jupyter Notebook
This will connect you to Jupyter

```bash
cd notebooks 
jupyter notebook
```
Select the Python environment containing the installed libraries.

Alternatively, open the project folder in Visual Studio Code and select the appropriate Python kernel to run the notebooks.

### Step 4: Run the notebooks
The processed datasets are already available in the `data/processed/` folder. Therefore, the research results can be reproduced without repeating the PDF extraction process.

Run the following notebooks in order using Run All:

| Notebook | Purpose |
|---|---|
| 05_Q1_exploratory_data_analysis.ipynb | Historical movement patterns and descriptive statistics |
| 06_q2_category_chargeability_analysis.ipynb | Chi-square tests and movement comparisons |
| 07_q3_prediction_model.ipynb | Historical-Only prediction model |
| 08_q3_external_events_model.ipynb | Historical + External Events prediction model |

The balanced versions of the predictive models are included within notebooks 07 and 08.

## Data Sources

The original Visa Bulletin PDFs were collected from the official U.S. Department of State Visa Bulletin archive:

https://travel.state.gov/content/travel/en/legal/visa-law0/visa-bulletin.html 

Sources for the external events are available in the `source_url` column of `external_events.csv`.

## AI Usage and Disclosure

In this project, OpenAI's ChatGPT was the only AI tool used. No agentic AI tools were used during the project.

First, ChatGPT was used to setting up Python and the Jupyter Notebook environment in Visual Studio Code and resolving technical issues related to the notebook environment. 

Then, ChatGPT was primarily used as a coding assistant and tutor, as well as for discussing experimental results, clarifying scientific and statistical terminology, editing the report, correcting grammar, and providing guidance on APA 7th edition formatting.

ChatGPT provided suggestions on statistical tests and predictive modeling techniques. However, final decisions regarding the project's methods, tests, and phases were made by the project owner after further research and evaluation of the course content and suggestions.

The overall project design, repository structure, research questions, and research objectives were determined by the project owner. The project owner also designed the datasets, categorized the values, and determined how the variables should be represented and calculated.

The project owner reviewed and tested the AI-assisted code and suggestions. All experimental results were obtained by running Python code on the collected datasets.

## Project Owner

Serra Tak
University of Maryland, College Park  
B.S. in Information Science  
INST414 - Data Science Techniques
