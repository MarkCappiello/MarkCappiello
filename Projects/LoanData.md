### IST-687 – Introduction to Data Science
This project was completed as part of a four-member team at Syracuse University. The project focused on applying statistical analysis, data visualization, and machine learning techniques to a real-world financial industry problem involving credit risk and loan repayment.

## Project Goals
The objective of this project was to analyze publicly available financial data from LendingClub, an online lending marketplace that connects borrowers with investors. The dataset, obtained from Kaggle, contained 9,578 loan records from 2007 through 2010.

## The primary goals of the project were to:
•	Identify borrower segments that were most likely to default on their loans.
•	Determine which financial and credit-related variables were the strongest indicators of loan repayment.
•	Develop and evaluate machine learning models to predict loan defaults.
•	Evaluate the effectiveness of LendingClub’s existing credit approval criteria.
•	Provide actionable business recommendations to improve lending decisions and reduce financial risk.

## Technologies Used
The project primarily utilized the R programming language for data preparation, statistical analysis, visualization, and predictive modeling.

## Technology	Purpose
R	Data processing, statistical analysis and predictive modeling
Kaggle	Source of financial and loan data
Tidyverse and dplyr	Data manipulation and preparation
ggplot2	Data visualization
caret	Machine learning, cross-validation and model evaluation
rpart and rpart.plot	Classification trees and visualization
kernlab and e1071	Machine learning classification
TensorFlow and Keras	Neural networks and deep learning

Several predictive modeling techniques were implemented, including logistic regression, support vector machines, classification and regression trees (CART), naïve Bayes classifiers, and neural networks. Models were evaluated using confusion matrices, accuracy scores, cross-validation, and different combinations of independent variables.
Actionable Insights Generated
The analysis identified several important findings that could help LendingClub improve its lending practices and credit risk management.
Overall loan default rate: 16.01%
Credit policy prediction accuracy (CART): 98.53%
Loan purpose	Default rate
Small business	27.79%
Educational	20.12%
Home improvement	17.01%
Other	16.60%
Debt consolidation	15.24%
Credit card	11.57%
Major purchase	11.21%

Small business and educational loans represented the highest-risk loan categories. The analysis also identified FICO scores, revolving credit utilization, and recent credit inquiries as important financial indicators.
Although the classification tree achieved 98.53% accuracy in predicting whether borrowers met LendingClub’s existing credit criteria, none of the predictive models significantly outperformed the baseline when predicting actual loan defaults.
This demonstrated that accurately reproducing an existing credit policy does not necessarily mean that the policy effectively predicts loan repayment.

The team recommended reevaluating the existing credit approval criteria, investigating additional borrower financial information, reconsidering the importance assigned to revolving credit utilization, and further refining predictive models to improve credit risk assessments.
My Specific Contribution to the Project

As a member of the project team, I contributed to the analysis of LendingClub’s loan data, the development and evaluation of predictive models, and the interpretation of the analytical results. I collaborated with my teammates to identify relationships between borrower characteristics and loan repayment outcomes. I also contributed to the development of business recommendations and the documentation of our findings. Given my professional background in the financial services industry, this project was particularly relevant to my interests in applying data science and machine learning to financial risk management.

 
