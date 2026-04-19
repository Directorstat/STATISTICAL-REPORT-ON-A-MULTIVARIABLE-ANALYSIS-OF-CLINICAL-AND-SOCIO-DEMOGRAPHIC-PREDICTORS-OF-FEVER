## Clinical and Socio-Demographic Predictors of Fever: A Multivariable Statistical Analysis

# Executive Summary

Fever is rarely a standalone symptom; it is a complex physiological response mediated by a patient’s metabolic state, age, and respiratory efficiency. 
This research analyzes a specialised clinical cohort (N=306) characterized by a high prevalence of Class III Obesity (Mean BMI: 40.23).

Through bivariate and multivariable modelling, this project identifies that while obesity provides the inflammatory baseline for febrile illness, 
the strongest unique predictors of fever are Age, Sleep Quality, and Respiratory Oxygen Gap.

# Background

In modern diagnostic medicine, the "traditional" understanding of fever is being reshaped by metabolic disorders. 
Obesity is not merely increased adiposity; it is a state of chronic, low-grade systemic inflammation.
This study bridges the gap in clinical literature by investigating how biomarkers like Nitrogen (BUN) and the Oxygen Gap interact with socio-demographic variables to predict febrile outcomes in a regional African population.

# Methodology

# Data Architecture

Sample Size: 306 hospital patients (Purposive sampling).

Variables: Age, BMI, Nitrogen levels, Carboxyhemoglobin, dual Oxygen readings (OXYGEN1/OXYGEN2), Sleep Quality, and Occupational roles.

Analysis Type, Purpose, Key Tests Used

Descriptive, Population profiling, "Frequency distribution, Means, SD"

Bivariate, Inter-variable relationships, "Independent T-Tests, One-Way ANOVA, Chi-Square"

Multivariable, Predictive Modelling, Binary Logistic Regression

# Key Findings

1. The Respiratory-Febrile Link
The "Oxygen Gap" proved to be a critical indicator of respiratory distress during fever.
Febrile Mean Gap: 0.2385Non-Febrile Mean Gap: 0.1255
Significance: p < 0.05. 
The oxygen gap nearly doubles during febrile states, suggesting severe metabolic strain.

2. The Obesity Paradox.
While chi-square analysis showed a significant association between Obesity and Fever (p = 0.025),
this effect disappeared in the multivariable model (p = 0.349).
Insight: In a population where 95.4% of patients are obese,
BMI acts as a "constant" background risk, but the specific trigger for fever is dictated by other physiological stressors.

4. Predictive Modeling (Logistic Regression)
The final model achieved an Overall Accuracy of 89.2% and a Nagelkerke R-Square of 0.667.
Age: For every one-year increase, the odds of fever decrease by 16.3% (Exp(B) = 0.837).
Sleep: Sleep issues are a significant negative predictor of febrile presentation (p < 0.05). 
Occupation: Specific roles (e.g., Engineers) showed a significantly higher likelihood of being febrile compared to students.

# Conclusions

Precision Diagnostics: Fever prediction in high-BMI populations should prioritize Oxygen Gap and Nitrogen balance over BMI alone.

Age Sensitivity: Younger patients in this cohort exhibited higher immune reactivity, manifesting as more frequent febrile states.

Resource Allocation: Healthcare systems can utilise these multivariable markers to identify high-risk patients earlier, particularly when "silent" inflammation may be masked by metabolic disorders.

# Author

Lead Researcher: Abdulrouf Waliyullahi Abiodun

Tools: Analysed using IBM SPSS Statistics v.26.
