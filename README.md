# exploring-visualizing-dataset
**Task Objective**
To learn how to load, inspect, and visualize a dataset to understand data trends and distributions.
**Dataset Used**
The Iris dataset, a classic dataset in machine learning and statistics. It contains 150 observations of iris flowers from three different species (setosa, versicolor, virginica), with four features measured for each flower: sepal length, sepal width, petal length, and petal width.
**Models Applied**
No predictive models were applied in this phase. The focus was on exploratory data analysis and visualization.

**Key Results and Findings**
Dataset Structure: The Iris dataset contains 150 rows and 5 columns (4 numerical features and 1 categorical species column).
Data Types: All four feature columns (sepal_length, sepal_width, petal_length, petal_width) are float64, and the species column is an object type.
Summary Statistics: Descriptive statistics revealed the range, mean, standard deviation, and quartiles for each numerical feature. For instance, sepal_length ranges from 4.3 to 7.9, while petal_length ranges from 1.0 to 6.9.
Feature Relationships (Pair Plot): The pair plot clearly showed distinct clusters for the setosa species, which is well-separated from versicolor and virginica. There is noticeable overlap between versicolor and virginica in some feature pairs, particularly sepal_length vs. sepal_width. petal_length and petal_width appear to be the most effective features for distinguishing between species.
Value Distributions (Histograms within Pair Plot): The histograms on the diagonal of the pair plot illustrated the distribution of each feature. petal_length and petal_width show multi-modal distributions, reflecting the different species.
Outliers (Box Plots): Box plots for each feature (sepal_length, sepal_width, petal_length, petal_width) were displayed. sepal_width showed a few potential outliers, particularly for species other than setosa, while other features generally exhibited symmetric distributions with few extreme values.
