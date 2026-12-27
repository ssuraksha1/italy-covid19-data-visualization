# Exercise 11 — Accessibility Check

## 1. Objective

The objective of this exercise was to review the accessibility and readability of the visualisations created for the project *COVID-19 in Italy: Pandemic Waves, Mortality and Vaccination Progress (2020–2023)*.

The review focused on chart titles, axis labels, legends, number formatting, colour use and the readability of the presented information.

## 2. Tools reviewed

The project uses three visualisation tools:

- Python Matplotlib
- Python Seaborn
- LibreOffice Calc

## 3. Accessibility improvements

### Seaborn visualisations

The following improvements were implemented:

1. **Monthly COVID-19 cases:** Improved the chart title and formatted the Y-axis to display full numbers with thousands separators instead of scientific notation.
2. **Monthly COVID-19 deaths:** Improved the chart title and formatted the Y-axis to display full numbers with thousands separators.
3. **Correlation heatmap:** Replaced technical variable names with readable labels and added a label to the colour scale identifying Pearson correlation.
4. **Vaccination progress:** Replaced technical legend labels with descriptive categories: At least one dose, Fully vaccinated and Booster doses. Different markers and line styles were added, together with a colourblind-friendly palette.

### Matplotlib visualisations

The Matplotlib charts were reviewed for titles, axis labels, legends and overall readability. The existing charts were retained without further modifications in this accessibility review.

### LibreOffice Calc visualisations

The three charts created in LibreOffice Calc were reviewed. Their existing layouts were retained without changes.

## 4. Accessibility considerations

The review considered the following points:

- Charts should have meaningful titles describing the information presented.
- Both axes should have clear and understandable labels.
- Legends should use descriptive names rather than technical dataset column names.
- Large numerical values should be formatted so they are easy to read.
- Different data series should, where possible, be distinguishable through more than colour alone.
- Heatmaps should explain what their colour scale represents.
- Charts should remain readable when viewed in the project report.

## 5. Limitations

This was a manual visual review, not a formal WCAG compliance assessment.

Some limitations remain:

- Colour contrast and readability may vary depending on the display and viewing conditions.
- The LibreOffice charts were not modified during this review.
- The existing Matplotlib charts were retained without further accessibility changes.
- The charts have not undergone formal screen-reader or automated accessibility testing.
- Additional text descriptions may be needed when the charts are included in the final report.

## 6. Evidence

The visualisation files are available in the repository:

- `visualisations/figure1_monthly_covid_cases.png`
- `visualisations/figure2_monthly_covid_deaths.png`
- `visualisations/figure3_hospital_icu_pressure.png`
- `visualisations/figure4_vaccination_progress_corrected.png`
- `visualisations/seaborn_figure1_monthly_cases.png`
- `visualisations/seaborn_figure2_monthly_deaths.png`
- `visualisations/seaborn_figure3_correlation_heatmap.png`
- `visualisations/seaborn_figure4_vaccination_progress.png`
- `visualisations/Italy_COVID_Visualisations.ods`

The Python notebook containing the visualisation code is available in the `code` folder.

## 7. Conclusion

The accessibility review helped improve the readability and interpretation of the Seaborn visualisations, particularly through clearer labels, improved number formatting and distinguishing line styles. The Matplotlib and LibreOffice visualisations were reviewed and retained. These improvements make the charts easier to understand, although further accessibility testing could be performed.
