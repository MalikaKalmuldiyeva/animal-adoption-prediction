# Predicting Animal Shelter Adoption

I built a logistic regression model to predict whether a shelter intake episode would end in adoption using information available at intake. This was an individual project for SDS 307 Regression Analysis.

## Data and approach

The Montgomery County, Maryland, OAS Animal Outcome dataset contains 40,721 intake-and-outcome episodes and 22 variables. Each row is a shelter episode. The same animal can appear more than once. I excluded returns to owners, leaving 31,645 episodes for the adoption versus other-outcome comparison.

I standardized age to years, flagged missing ages, and created features for breed group, color, and intake month. I excluded length of stay and outcome-related fields to reduce data leakage. Using a stratified 70/30 train-test split, I compared a majority-class baseline, a simple logistic model, and a full logistic model.

## Results on the test set

| Model | Accuracy |
| --- | ---: |
| Always predict adoption | 63.04% |
| Simple logistic regression | 64.76% |
| Full logistic regression | 71.48% |

At a 0.50 classification threshold, the full model correctly identified **94.82% of adoptions** and **31.66% of other retained outcomes**. Looking at recall by outcome showed where the model struggled. A future evaluation could group the split by animal ID to better estimate performance on animals the model has never seen.

## Explore the project

- [Python notebook](HW2_Kalmuldiyeva_Malika%20%281%29.ipynb) — preparation, modeling, and evaluation using pandas and scikit-learn.
- [Project report](HW2_Kalmuldiyeva_Malika%20%283%29.pdf) — methods and interpretation.

To rerun the analysis in Jupyter, obtain the original OAS Animal Outcome dataset and update the notebook's input path to match where you saved it. The repository contains the notebook and reports.
