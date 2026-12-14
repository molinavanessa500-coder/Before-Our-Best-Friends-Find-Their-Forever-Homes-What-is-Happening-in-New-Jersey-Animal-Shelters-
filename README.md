# Before Our Best Friends Find Their Forever Homes: What is Happening in New Jersey Animal Shelters
## An Analysis of Animal Impounds, Adoptions, Redemptions, and Euthanasias Throughout New Jersey Shelters in 2023.
Project Overview

The purpose of this project was to analyze the New Jersey Department of Health Infectious and Zoonotic Disease Program's “2023 Animal Intake and Disposition Details by County” report. It examines animal shelter activity across New Jersey counties and individual facilities, focusing on animal impoundment, adoption, redemption, and euthanasia. The overall goal was to identify patterns in animal impoundment, adoption, redemption, and euthanasia across New Jersey counties and the 90 individual shelters within the report. This analysis can help provide a better understanding of animal shelter activity and outcomes throughout the state.

Project Questions: The project addresses these questions:
1. Which county had the most animals in impound?
2. In the county with the most impounded animals, which shelter had the most?
3. Which animal type had the highest adoption rate?
   - Which county had the most adopted animals?
4. Which animal type had the highest euthanasia count in each county?
5. Which three shelters had the most redeemed animals?
   - Which animal type was redeemed most often at each of those shelters?

Tools and Methods
The analysis was completed in Python using Jupyter Notebook. The project uses:
- Pandas to import, organize, clean, filter, group, and aggregate the shelter data.
- NumPy to support calculations.
- Matplotlib to create data visualizations.
- Seaborn to create charts.

The notebook calculates totals for impounded, adopted, redeemed, and euthanized animals, groups records by county or facility, compares animal types, and visualizes key findings.

Key Findings
- Morris County had the most animals impounded, with 5,014.
- St. Hubert's Animal Welfare Center had the most impounded animals within Morris County, with 4,056.
- Cats had the highest adoption rate at 61.53%, compared with 57.05% for other animals and 52.79% for dogs. 
- Camden County had the highest total number of adopted animals, with 3,880.
- Cats were the most euthanized animal type in 16 of New Jersey's 21 counties. Ocean County had the highest euthanasia count for cats, at 476. Hudson County reported zero euthanasias.
- The three shelters with the most redeemed animals were South Jersey Regional Animal Shelter (604), Burlington County Animal Shelter (564), and Monmouth County SPCA (487). Dogs were the most redeemed animal type at all three shelters.

Repository Files
- original_shelter_pound_county_dataset_2023.pdf: The original “Animal Intake and Disposition Details by County” PDF report
- Final_Project_NJ Animal Shelter Analysis_2023: a WordDocument summarizing my project report and describing the purpose, tools, research questions, findings, recommendations, and possible future analysis.
- Final Project.ipynb: Jupyter Notebook containing the Python analysis, calculations, grouped summaries, visualizations, and written interpretations for the project questions.
- Milestone2_Final Project: Jupyter Notebook containing the collection of data and completing initial exploratory analysis of the dataset.
- Milestone 3_Final Project: Jupyter Notebook containing methods used to create the cleaned dataset.
- Milestone4_Final Project: Jupyter Notebook containing aggregate functions to 2 out of 7 of my questions. 
- dataclean_nj_shelter_pound_county_detailed_2023: cleaned facility-level data used by the notebook.
- nj_shelter_pound_county_detailed_2023: original CSV conversion of the New Jersey county and shelter report.
- FinalProject.pptx: Presentation summarizing the project purpose, data and tools, major findings, future work, and appendix information.

Data Source and Important Note
- The source dataset is the New Jersey Department of Health's 2023 Animal Intake and Disposition Details by County:
- New Jersey Department of Health — 2023 Animal Intake and Disposition Details by County (PDF)
- The report describes a voluntary survey. Facilities that did not submit a report are listed with zero animals impounded. Those facility records were kept during cleaning so that facilities reporting zero impounded animals were not inadvertently excluded.

Recommendations and Future Work
- The insights suggest that animal-welfare organizations may want to review shelter capacity and resource needs in counties with high impoundment totals, particularly Morris County. Additional support for adoption and redemption programs may also help improve animal outcomes.
- Future analysis could compare multiple years of shelter data, investigate why some counties have higher intake or euthanasia totals, and incorporate additional information such as shelter capacity and animal characteristics (including breed, age, sex, and length of stay).
