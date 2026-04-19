# Description
Grad50400 – Course Project
Graduate course project repository for GRAD 50400.
This project focuses on applying software engineering and data analysis principles to design, implement, test, and evaluate a non-trivial system using real or semi-realistic data.

# Details 
This repository contains the implementation of a structured data processing and analysis workflow, which includes:

Collecting or loading structured data
Cleaning and validating inputs
Performing analysis, transformation, or modeling
Producing interpretable outputs such as metrics, summaries, or visualizations

The project may be executed as:

A scripted pipeline,
A notebook-based analysis,
Or a combination of both

# Prerequisites

Python 3.8+
Git
Virtual environment tool (venv, conda, etc.)

Optional (depending on assignments):

Jupyter Notebook
SQLite / PostgreSQL
NumPy, Pandas, Matplotlib, etc.

# Setup instructions

Clone the repository
git clone https://github.com/kiharsha/Grad50400.git
cd Grad50400

Create and activate a virtual environment
python -m venv venv
source venv/bin/activate   # macOS / Linux
venv\Scripts\activate      # Windows

Install dependencies
pip install -r requirements.txt

## Repository Structure

```text
Grad50400/
├── Checkpoint1/
│   ├── Grad50400_DataExploration.py
├── Checkpoint2/
│   ├── Grad50400_Second Team Project assignment.py/
├── Code
│   ├── RandomForest/
    │   ├── Random Forest coding for Team Project.py/
│   ├── XGBoost/
    │   ├── Course Project with XGBoost.py/
└── README.md
