HR Analytics & Machine Learning Project
An exploratory HR analytics and machine learning project focused on
working with employee data. The repository contains notebooks for
HR-related questions and solutions, along with raw and processed
datasets.
Project Overview
Human Resources teams work with employee data to understand workforce
trends and support better people-related decisions. This project
provides a notebook-based workspace for exploring HR data, preparing
datasets, and investigating employee attrition and performance-related
information.
Objectives
- Explore and understand the available HR dataset.
- Prepare and clean employee data for analysis.
- Maintain a cleaning log to document data-cleaning work.
- Explore relationships between employee attrition and
  performance-related factors.
- Investigate potential high-potential employee flight risks.
- Work through the HR machine-learning questions and their solutions
  in Jupyter notebooks.
Repository Structure
Hr-HCL-Project/
│
├── Project_SOLUTIONS.ipynb
├── hr_ML_Project_QUESTIONS.ipynb
├── hr_attrition_performance.csv
├── hr_cleaned.csv
├── cleaning_log.csv
├── high_potential_flight_risks.csv
└── README.md
Files and Folders
  File                                Description
  Project_SOLUTIONS.ipynb           Notebook containing project
solutions and analysis.

  hr_ML_Project_QUESTIONS.ipynb     Notebook containing HR
machine-learning project questions
and related work.

  hr_attrition_performance.csv      HR data relating to employee
attrition and performance.

  hr_cleaned.csv                    Cleaned HR dataset for analysis.

  cleaning_log.csv                  Log of data-cleaning activities.
high_potential_flight_risks.csv   Dataset relating to potential
flight risks among high-potential
employees.
Tools and Technologies
The repository uses Jupyter Notebook and CSV datasets. The analysis
notebooks are intended to be run in a Python environment. Depending on
the notebook cells, the project may use common Python data-analysis and
machine-learning libraries such as:
- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
Install only the packages imported by the notebooks if your environment
does not already contain them.
Getting Started
1. Clone the repository
git clone https://github.com/ShivamNegi17/Hr-HCL-Project.git
cd Hr-HCL-Project
2. Create and activate a virtual environment (recommended)
python -m venv venv
Windows
venv\Scripts\activate
macOS / Linux
source venv/bin/activate
3. Install the notebook environment
python -m pip install --upgrade pip
pip install jupyter pandas numpy matplotlib seaborn scikit-learn
If a notebook reports a missing module, install that module in the
active environment.
4. Launch Jupyter Notebook
jupyter notebook
Open either notebook from the Jupyter interface:
- hr_ML_Project_QUESTIONS.ipynb
- Project_SOLUTIONS.ipynb
Run the cells in order. Keep the CSV files in the repository directory
(or update the notebook file paths if you move them).
Project Workflow
1. Data inspection: Load the HR CSV data and examine its columns,
   structure, and values.
2. Data cleaning: Prepare the data for analysis and refer to
   cleaning_log.csv for recorded cleaning activity.
3. Data analysis: Explore employee attrition and
   performance-related information.
4. Risk exploration: Review the high-potential employee flight-risk
   dataset.
5. Notebook exercises and solutions: Use the question and solution
   notebooks to follow the project work.
Note: The exact analyses, models, evaluation metrics, and results
should be taken from the executed notebooks. This README does not
claim model accuracy or specific findings that are not documented
here.

Dataset Notes
The CSV files are part of this repository. Before using them in another
project, check their column definitions, data types, missing values, and
any data-privacy restrictions. Treat employee-related information as
confidential and do not publish personal or sensitive records.
Future Improvements
- Add a clear data dictionary describing each dataset column.
- Document the algorithms and machine-learning models used.
- Include evaluation metrics and visualizations from the completed
  analysis.
- Add reproducible dependency versions in a requirements.txt file.
- Document key findings and practical HR recommendations.
Contributing
Contributions and suggestions are welcome. You can fork the repository,
create a feature branch, make your changes, and submit a pull request.
Author
Shivam Negi

GitHub: @ShivamNegi17
License
No license is currently specified in this repository. Contact the
repository owner before reusing or distributing the project.
