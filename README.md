# Student Grade Analytics Tool

A command-line Python tool for inputting, validating, and storing student exam records, with a NumPy-powered analytics module for statistical analysis.

## Features
- Input student names and exam scores with validation (rejects numbers in names, letters in scores)
- Store records in CSV format
- View stored records in a formatted table
- Compute per-exam and class-wide statistics: mean, median, standard deviation, min, max
- Calculate pass/fail counts and overall pass percentage (passing threshold: 60)

## Usage
1. Run write-grades.py to input and save student exam data:
   python write-grades.py

2. Run analyze-grades.py to view statistical analysis of the saved data:
   python analyze-grades.py

## Requirements
- Python 3
- NumPy (pip install numpy)

## Author
Aaden Gabriel Abarintos — GitHub: https://github.com/7aaden | LinkedIn: https://linkedin.com/in/aaden-gabriel
