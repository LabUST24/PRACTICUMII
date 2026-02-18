# PRACTICUMII
Repository for Practicum II MSDS 6382
README: Predictive Maintenance in Manufacturing Using Sensor Data 
Overview
This repository contains the research and analysis conducted for the study titled "A Systematic Literature Review on Predictive Maintenance in Manufacturing Using Sensor Data".  The study explores the application of Predictive Maintenance (PdM) as a data-driven approach to anticipate equipment failures in manufacturing environments.  By leveraging real-time sensor data, machine learning techniques, and big data analytics, PdM aims to reduce downtime, optimize maintenance schedules, and improve operational efficiency. 
Objectives
The primary objectives of this study are:
1.	Evaluate Machine Learning Models: Assess the effectiveness of various machine learning models in predicting equipment failures using industrial sensor data. 
2.	Identify Challenges: Highlight key data quality and integration challenges that hinder PdM implementation.
3.	Develop a PdM Framework: Propose a data-driven framework to enhance operational reliability and reduce downtime. 
4.	Align with Industry 4.0 Goals: Integrate PdM strategies with Industry 4.0 principles, such as real-time responsiveness and scalable system architectures. 
5.	Assess Practical Impact: Evaluate the impact of PdM on maintenance costs, machine uptime, and decision-making efficiency. 
Methodology
The study employs a mixed-methods systematic literature review, analyzing 30–50 peer-reviewed studies, industry reports, and case studies published between 2017 and 2023.  Additionally, the ai4i2020.csv dataset from the UCI Machine Learning Repository was used for data extraction and analysis.  Key methods include:
1.	Exploratory Data Analysis (EDA): Using Python libraries (pandas, numpy, matplotlib, seaborn) to identify patterns and relationships in the dataset. 
2.	Data Preprocessing: Encoding categorical variables, normalizing continuous features, and addressing class imbalance using stratified sampling.
3.	Model Development: Training a Random Forest Classifier with selected features to predict machine failures. 
4.	Model Evaluation: Assessing performance using metrics such as accuracy, precision, recall, F1-score, and confusion matrix. 
5.	Feature Importance Analysis: Identifying key predictors of machine failure, such as tool wear, torque, and rotational speed. 
Results
The Random Forest Classifier achieved high performance metrics:
•	Accuracy: 99% 
•	Precision: 1.00 
•	Recall: 0.97 
•	F1-Score: 0.99 
The model effectively addressed class imbalance, with only 3.39% of instances labeled as machine failures.  Feature importance analysis revealed that tool wear, torque, and rotational speed were the most significant predictors of machine failure.  An interactive dashboard was developed using Streamlit to visualize predictions, feature importance, and model reliability metrics. 
Key Insights
•	PdM systems leveraging machine learning and big data analytics can significantly improve maintenance outcomes compared to traditional methods. 
•	Challenges such as inconsistent data quality, class imbalance, and integration with legacy systems must be addressed for successful PdM implementation. 
•	Future research should explore time-series data, advanced sampling techniques (e.g., SMOTE), and alternative machine learning models like XGBoost or neural networks.
Future Work
The study highlights the need for further exploration of:
•	Time-series data to capture temporal patterns in machine behavior. 
•	Advanced techniques to address class imbalance and improve model generalization. 
•	Comparative analysis of alternative machine learning algorithms for PdM.
Acknowledgments
Special thanks to Laurence de Jong for contributing to this study.
References
The study draws on 31 references, including peer-reviewed articles and industry reports.  For a complete list, refer to the "References" section in the document.
Contact
For questions or collaboration opportunities, please reach out via https://blackboard.stthom.edu.

