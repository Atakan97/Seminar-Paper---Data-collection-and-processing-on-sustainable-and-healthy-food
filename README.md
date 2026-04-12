# Seminar Paper and Code

This repository contains the seminar paper and implementation code for the **Data Collection and Processing on Sustainable and Healthy Food** project.

The project focuses on collecting, cleaning, and processing food-related data to support analysis in the context of sustainability and healthy eating.

## Repository Contents

- implementation_code.ipynb: main analysis notebook
- Seminar_Paper.pdf: seminar paper
- anonymized_user_profile.csv: profile data with BMI fields
- user_additional_profile.csv: questionnaire responses
- question.csv: questionnaire data
- food_recipeintake.csv: recipe intake data
- minimized_recipes.csv: reduced recipe dataset
- user_load_util.py: data loading helpers

## What the project does

- calculates BMI from height and weight
- loads and maps questionnaire items
- visualizes motivation-related distributions
- analyzes correlations between motivation, BMI, and age

## How to run

1. Clone the repository:

```bash
git clone https://github.com/Atakan97/data-sustainable-food
cd data-sustainable-food
```

2. Open the notebook:

```bash
jupyter notebook
```

3. Run `implementation_code.ipynb` step by step to reproduce the workflow.

## Technologies Used

- Jupyter Notebook
- Python
- Data processing and analysis libraries used within the notebook

## License

See LICENCE.txt.
