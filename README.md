**Drug Resistance Survey (DRS) Analysis – Nepal**
🔍 Overview

This repository contains R code and analytical workflows used for the analysis of the National Tuberculosis Drug Resistance Survey (DRS) in Nepal. The analysis focuses on estimating the prevalence of drug resistance using survey-weighted methods to account for the complex sampling design.

**🎯 Objectives**
Estimate national and sub-national prevalence of drug-resistant TB
Apply appropriate survey design adjustments (weights, stratification, clustering)
Generate reproducible and transparent analytical outputs
**🧪 Methods**
**Study Design**

The survey follows a stratified, multi-stage sampling design, ensuring representativeness across geographic and administrative levels.

**Statistical Approach**

Analysis is conducted using the R statistical environment, primarily leveraging the survey package.

Key steps include:
	Defining survey design objects with weights, strata, and clusters 
	Estimating prevalence using: 
p ̂=(∑w_i y_i)/(∑w_i )
	Where: 
	w_i= sampling weight 
	y_i= outcome (e.g., drug resistance status) 
	Implementation using: 
	svymean() for weighted prevalence estimation 
	svyby() for subgroup analysis

**📈 Key Outputs**
Weighted prevalence estimates with 95% confidence intervals
Disaggregated results by:
Province
Ecological zone
Demographic characteristics

**🤝 Contributions**

This repository is intended for learning and reproducibility. Suggestions and improvements are welcome.
