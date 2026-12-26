# Exercise 7 — Testing Different Visualization Tools and Libraries

## 1. Objective

The objective of this exercise was to test different visualization libraries and tools using the COVID-19 dataset for Italy (2020–2023). The aim was to compare their capabilities and identify their advantages and limitations.

## 2. Tools tested

### Matplotlib
Used to create the main project charts:
- Monthly COVID-19 cases.
- Monthly COVID-19 deaths.
- Hospital and ICU pressure.
- Vaccination progress.

### Seaborn
Tested using the same monthly dataset to create:
- Monthly COVID-19 cases.
- Monthly COVID-19 deaths.
- Correlation heatmap of cases, deaths, hospital patients and ICU patients.
- Vaccination progress.

### LibreOffice Calc
Used to create:
- Monthly COVID-19 cases and deaths, with secondary Y-axes.
- Hospital and ICU patients, using a combination chart.
- Vaccination progress.

## 3. Comparison

Matplotlib provided detailed control over chart design and formatting. Seaborn offered convenient statistical visualisations and made creating a correlation heatmap easier. LibreOffice Calc provided interactive spreadsheet-based chart creation.

Matplotlib and Seaborn are Python visualisation libraries, while LibreOffice Calc is a separate spreadsheet application.

## 4. Conclusion

Testing these tools demonstrated that the same dataset can be explored through different visualisation approaches. Matplotlib was used for the main project charts, Seaborn for alternative visualisations and correlation analysis, and LibreOffice Calc for spreadsheet-based charts.

Each tool offered different advantages. The comparison helped identify suitable approaches for communicating the project's findings.

## 5. Evidence and files

- Python notebook: `code/Italy_COVID19_Data_Visualization.ipynb`
- Matplotlib charts: `visualisations/`
- Seaborn charts: `visualisations/`
- LibreOffice workbook: `visualisations/Italy_COVID_Visualisations.ods`
