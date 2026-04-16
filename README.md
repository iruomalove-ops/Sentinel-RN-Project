# RN Sentinel – Automated Signal Detection & Drug Safety Pipeline

## Overview
RN Sentinel is an end-to-end Pharmacovigilance (PV) project designed to bridge clinical expertise with data science. This project implements an active surveillance framework—modeled after the FDA Sentinel System—to identify, validate, and prioritize potential safety signals in medical product data.

## Mission
As a Registered Nurse transitioning into Drug Safety, I built this project from the ground up to demonstrate how clinical logic can be automated to detect "disproportionate reporting" of adverse events. The goal is to move beyond passive reporting into proactive, data-driven signal management.

## Core Objectives
- **Data Architecture:** Design a relational database (Oracle/SQL) to house adverse event (AE) reports and patient demographics.
- **Signal Detection Logic:** Develop automated scripts to calculate disproportionality scores (such as PRR/ROR) to flag unexpected drug-event combinations.
- **Clinical Triage:** Implement a logic-based triage system to rank signals by severity, frequency, and public health impact.
- **Version Control:** Utilize Git/GitHub to manage the codebase and ensure transparency in the analytical methodology.

## Technical Toolkit
- **Language:** Python (Logic & Analytics)
- **Database:** SQL (Oracle Database Management)
- **IDE:** Visual Studio Code
- **Version Control:** Git & GitHub

## GitHub Repository Setup
- **Repository Name:** `RN-Sentinel`
- **Description:** RN Sentinel is an end-to-end Pharmacovigilance (PV) project designed to bridge clinical expertise with data science.

## Suggested Project Structure
```
RN-Sentinel/
├── data/               # Data ingestion and staging scripts
├── db/                 # SQL schema and Oracle integration scripts
├── models/             # Signal detection and analytics code
├── triage/             # Clinical triage and ranking logic
├── tests/              # Unit and integration tests
├── notebooks/          # Exploratory analysis and documentation notebooks
├── README.md           # Project overview and usage
└── requirements.txt    # Python dependencies
```

## How to Use
1. Clone the repository: `git clone https://github.com/<your-org>/RN-Sentinel.git`
2. Set up your Python environment and install dependencies.
3. Configure database connection details for Oracle.
4. Run the signal detection pipeline and review triage results.

## Goals
- Automate detection of safety signals from adverse event data.
- Integrate clinical judgment into data-driven signal prioritization.
- Build a reproducible and transparent PV workflow.
