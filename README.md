## Simulated Study of Preventative Care and Cardiovascular Event Outcomes

### Overview
This project is a simulated study exploring association between preventative care in patients and the occurrence of a cardiovascular event over a 5 year period. All data was simulated and the analysis was designed to mirror methods commonly used in biostatistics and similar areas of research. All elements of this project have been generated for demonstration and skill-building purposes only and are not true representations of the relationship between preventative care, health risk factors and cardiovascular events.

### Research Question
Does preventative care reduce the hazard of experiencing a cardiac event in a patient pool adjusted based on demographics and clinical risk factors?

### Study Design
- Design: Simulated observational study
- Population: N = 10000 adults from ages 30 to 85
- Follow-up Period: 60 months
- Exposure: Preventative care or no preventative care
- Outcome: Time to first cardiac event
- Censoring: Administrative and random right censoring

### Data Generation:
Data was generated using a mechanism that incorporated demographic characteristics (age and sex) and clinical risk factors (Body Mass Index (BMI), smoking, diabetes, hypertension). Individuals with chronic conditions were more likely to receive preventative care. The likelihood of receiving preventative care based on risk factors and conditions was randomly generated based on logical factors and is not representative of any true likeliness to receive care based on each factor or condition. Event times were simulated using an exponential survival model with a baseline hazard to produce more realistic incident rates of cardiovascular events over the 5 year period. 

### Statistical Methods
#### Descriptive Analysis
- Baseline characteristics were summarized by preventative care status
- Event rates were reported for exploratory purposes

#### Survival Analysis
- Kaplan-Meier methods were used to estimate event-free survival
- Risk table was included to assess the number of patients at risk over time
- A Cox model was fit to estimate the adjusted hazard ratios

#### Covariates 
- Age, BMI, smoking status, diabetes, hypertension

### Results
- Preventative care for patients was associated with a lower hazard of cardiovascular events
- The hazard ratio for preventative care was ~0.61 
- The Kaplan-Meier curve demonstrates a sustained separation between groups who received care and those who did not
- Note results may vary due to the randomness in the simulated data

### Interpretation
Results from this simulated study suggest that under the random conditions and likeliness of factors introduced into the model, regular preventative care is associated with imporoved cardiovascular outcomes when compared to no introduction of preventative care. Due to the limiations of this study being randomly generated and not representative of real patient data, no inferences can be made to accurately depict the relationship between preventative care and the risk of cardiovascular events in patients. Preventative care was also introduced as a binary variable and is not representative of the amount of duration of preventative care provided. The study can be interpreted as an exploratory project for practice using the tools and packages associated with a project of this calibur. 

### Tools and Packages Used
- R
- dplyr
- ggplot2
- survival
- survminer
- gtsummary
- broom

### Author
Kyle Roth
M.S. Data Science
