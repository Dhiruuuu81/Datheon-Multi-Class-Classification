Multi-Class Benchmark Classification Pipeline
Project Overview
This project builds a multi-class machine learning classification pipeline using the Iris dataset. It compares two classification algorithms:
1. Logistic Regression
2. Decision Tree Classifier
The goal is to train both models and evaluate their performance using standard classification metrics and visualizations.
Dataset
The project uses the Iris dataset, which contains measurements of iris flowers and their species labels.

The dataset file used in this repository is:
- iris.csv
Project Workflow
The notebook follows these main steps:
1. Import the required Python libraries.
2. Load and explore the Iris dataset.
3. Check the dataset structure, summary statistics, missing values, and class distribution.
4. Perform exploratory data analysis using:
   - Count plots
   - Histograms
   - Seaborn pairplot
   - Correlation heatmap
5. Separate the features and target variable.
6. Split the data into training and testing sets using an 80:20 ratio.
7. Scale the features using StandardScaler.
8. Train Logistic Regression and Decision Tree models.
9. Evaluate both models using Accuracy, Precision, Recall, and F1-score.
10. Visualize confusion matrices and decision boundaries.
Models Used
Logistic Regression
A classification algorithm used to predict the flower species based on the input measurements.
Decision Tree Classifier
A tree-based classification algorithm that learns decision rules from the training data.
Evaluation Results
The notebook reports the following results on its test set:
Metric	Logistic Regression	Decision Tree
Accuracy	93.33%	93.33%
Precision (macro)	93.33%	93.33%
Recall (macro)	93.33%	93.33%
F1-score (macro)	93.33%	93.33%


Both models achieved the same reported scores on this train-test split.
Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
How to Run the Project
1. Clone or download this repository.
2. Install the required libraries:
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
3. Open the project folder in VS Code or Jupyter Notebook.
4. Open classification_pipeline.ipynb.
5. Make sure iris.csv is in the same folder as the notebook.
6. Run the notebook cells from top to bottom.
Repository Structure
Datheon-Multi-Class-Classification/
│
├── classification_pipeline.ipynb
├── iris.csv
└── README.md
Conclusion
This project demonstrates a complete multi-class classification workflow using the Iris dataset. Logistic Regression and Decision Tree were trained and evaluated using the same train-test split. Both models achieved 93.33% for the reported evaluation metrics on this experiment.

The project also uses exploratory visualizations, confusion matrices, and decision boundary plots to help understand the dataset and model predictions.
