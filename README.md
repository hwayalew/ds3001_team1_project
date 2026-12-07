# DS 3001 Semester Project

Fork this repository once for your team and use the fork as the single record of your semester project.

## Project information

- **Project title:** Using Online Customer Ratings to Examine Restaurant Health Inspection Results
- **Team members:** Raffaella Alpaca, Helen Ayalew, Angel Pavu
- **Repository URL:** https://github.com/hwayalew/ds3001_team1_project

## Overview of Project
Our goal for this project is to compare online customer ratings on restaurants with the health-inspection results in Fairfax County and Falls Church to determine whether the restaurants customer ratings and health inspections are correlated.

We got our data sets from Health Food Inspection Results with a total of 13,271 inspections across 3,840 restaurants and Google Reviews of restaurants in Fairfax County and Falls Church included 876 local restaurants listing.

One of the main challenges of this project was combining two datasets that did not share a common identifier. We developed a matching process using restaurant names, addresses, and locations to create a reliable dataset for our analysis. We also incorporated additional features, such as the number of customer reviews, price categories, and previous inspection history.

Throughout this project, we explored different machine learning techniques, including logistic regression, decision trees, and random forests, to understand which factors provide useful information about restaurant health inspection outcomes. We compared these models using different feature combinations and evaluation methods to better understand their strengths and limitations.

Beyond predicting inspection outcomes, this project highlights the importance of understanding what online customer ratings actually represent. While customers may associate higher ratings with better overall restaurant quality, these ratings may not necessarily reflect food safety practices or compliance with health regulations.

## Repository structure

```text
.
├── README.md
├── notebook.ipynb
├── final_report.docx
├── Fairfax_fallsChurch_inspection.ipynb
└── data/
    └── fairfax_falls_church_google_restaurants.csv
    └── food_inspections_all.xlsx
```

- `README.md` is the file that overviews the project contents and files.
- `notebook.ipynb` is the primary notebook. It runs from beginning to end
  and reproduce the results reported in `final_report.docx`.
- `final_report.docx` is the required report template. Complete it without
  changing the filename.
- `Fairfax_fallsChurch_inspection.ipynb` is the notebook we used to extract the data from the website to `food_inspections_all.xlsx`
- `data/` contains the data needed to reproduce the analysis or instructions
  for obtaining data that cannot be included in the repository.
- `fairfax_falls_church_google_restaurants.csv`is the data set that contains Fairfax and Falls Church customer restaurant ratings.
- `food_inspections_all.xlsx` is the data set that contains Fairfax and Falls Church Health Food Inspections Results.
