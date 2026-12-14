### IST 707 – Applied Machine Learning. This group project was completed with Charles Lazaroni and Lucas Attias. It applied machine learning to a real-world business problem in the wine industry, addressing the needs of consumers, distributors and wineries.

## Project Goals
Our goal was to transform approximately 130,000 Wine Enthusiast reviews from 2017–2018, obtained through Kaggle, into useful information for purchasing and production decisions. The dataset contained 14 columns, including wine ratings, price, grape variety, geographic origin, winery, reviewer and written descriptions.
•	Identify patterns in wine characteristics and the ratings assigned by sommeliers.
•	Develop reviewer taste profiles and a recommendation system to help consumers and distributors discover similar wines.
•	Build and compare classification models that predict low, medium or high wine quality ratings.
•	Provide wineries with insights into grape varieties and geographic characteristics associated with favorable ratings.

## Technologies Used
The project used dataframe-based data processing, exploratory data analysis, natural language processing and machine learning. The reported workflow is consistent with Python and its data science ecosystem, although the report does not explicitly name the programming language or libraries.

## Data preparation included missing-value imputation and removal, one-hot encoding, standard scaling, interquartile range (IQR) outlier treatment, tokenization and stop-word removal. Histograms, scatterplots, pair plots, correlation matrices and word clouds supported exploratory analysis. K-means clustering, principal component analysis (PCA) and Euclidean distance supported pattern discovery and recommendations. Supervised models included gradient-boosted and bagged decision trees, random forest and support vector machines (SVM), evaluated using cross-validation, precision, recall, F1-score and accuracy.

## Actionable Insights Generated
Consumer and distributor insights. The analysis revealed substantial differences in the way sommeliers assign ratings. Some reviewers regularly awarded scores above 90, while others rarely did so. Bordeaux, Port and Champagne appeared prominently among highly rated reviews, while Rosé and Portuguese white wines were overrepresented among lower-rated reviews. These patterns can help consumers interpret ratings in the context of reviewer preferences rather than treating every score as directly comparable.

The team also developed a wine recommendation system using price, region, variety and winery. PCA reduced the feature space, and Euclidean distance identified similar wines. The example on page 6 of the report demonstrates how the system returned comparable Chilean Cabernet Sauvignon wines at similar prices. The prototype could help consumers narrow their choices and distributors identify comparable products, although recommendation quality was not formally quantified.
Winery insights. The United States, France and Italy accounted for the largest numbers of wines represented in the dataset. Italy showed a slightly higher share of highly rated wines than the other two countries. The normalized chart on page 7 also highlighted differences among less-represented countries. These results can guide further investigation of regional and grape-variety characteristics, but should not be interpreted as representative of all wine production.
Gradient boosting was the strongest of the tested quality classifiers. Its moderate performance suggests that it is best used as an exploratory decision-support tool rather than a definitive predictor of wine quality.
Model	Test accuracy	5-fold CV accuracy
Gradient-boosted tree	57%	54.15%
Bagged tree	56%	51.29%
Random forest	53%	Not reported
SVM	54%	Not reported

## My Specific Contribution
As a member of the project team, I collaborated in applying machine learning and data analysis to wine ratings and consumer preferences. My contribution included.  I helped connect our analytical findings to practical business decisions for consumers, distributors and wineries. This project strengthened my understanding of how machine learning can support business analytics and stakeholder decision-making.

