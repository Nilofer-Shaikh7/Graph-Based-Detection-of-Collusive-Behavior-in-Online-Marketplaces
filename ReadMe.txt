Readme File for: Updated-Graph-Based-Detection-of-Collusive-Behavior-in-Online-Marketplaces.ipynb
============================================================

Folder Structure and Required Files
============================================================

Place the files in your OneDrive project folder as follows:

Project root folder (for example: GraphFraudProject/)

Updated-Graph-Based-Detection-of-Collusive-Behavior-in-Online-Marketplaces.ipynb

amazon_reviews.csv

readme.txt (this file)

The notebook currently expects the CSV file at a path stored in the variable CSV_PATH.

If you put amazon_reviews.csv in the same folder as the notebook, set:

text
CSV_PATH = "amazon_reviews.csv"
inside the notebook.

If your CSV is somewhere else, change CSV_PATH to the correct full path (for example: "C:/Users/YourName/Downloads/amazon_reviews.csv").

============================================================
2. Software and Environment Setup
Install Anaconda (if not already installed).

Create a new environment (name can be anything, for example: gnn-env):

Open Anaconda Prompt (Windows) or terminal (macOS/Linux).

Run:

conda create -n gnn-env python=3.11
conda activate gnn-env

Install required Python packages in that environment:

text
pip install pandas==2.3.3
pip install scikit-learn==1.7.2
pip install matplotlib seaborn
pip install networkx
pip install node2vec
Install Jupyter if it is not already installed in this environment:

text
pip install jupyter
============================================================
3. How to Open the Notebook
Activate the environment:

text
conda activate gnn-env
Change directory to the project folder where the notebook is stored:

text
cd <path_to_your_project_folder>
Start Jupyter Notebook:

text
jupyter notebook
In the Jupyter browser window, navigate to and open:

text
Updated-Graph-Based-Detection-of-Collusive-Behavior-in-Online-Marketplaces.ipynb
============================================================
4. How to Arrange and Check the Data Path
Ensure the file amazon_reviews.csv is present either:

In the same folder as the notebook, or

At the exact path you set in CSV_PATH.

In the notebook, find the cell with a comment similar to:

text
# Path to your big CSV
CSV_PATH = "..."
Set CSV_PATH to the correct location of amazon_reviews.csv, for example:

text
CSV_PATH = "amazon_reviews.csv"
Run that cell after editing so the path is updated in memory.

============================================================
5. Execution Order (Step-by-Step)
Run the notebook cells from top to bottom in this order:

Title and Problem Statement (Markdown)

These are documentation only; no code to run.

Imports and Environment Check

Run the code cells under the section:

"1. Imports and environment check"

These cells import libraries and print Python, pandas, and scikit-learn versions.

Data Set and Loading

Confirm CSV_PATH is correct.

Run the cells under:

"Data Set"

"2. Load a manageable subset"

These cells load a subset of the dataset (around 250,000 rows) and print the shape and a sample of the data.

Pre-processing and Feature Engineering

Run all subsequent code cells that:

Clean and convert price, rating, verified, reviewTime.

Encode user and item IDs.

Create time features (year, month, day).

Compute user and item statistics.

Compute monthly review counts.

Compute a suspicion_score and binary isfraud label.

At the end of this step, the dataframe should have columns such as user_idx, item_idx, suspicion_score, and isfraud.

Train/Validation/Test Split

Run the cell that creates:

X_train, X_val, X_test

y_train, y_val, y_test

This prepares data for the supervised models.

Graph Construction (Review–Review Graph)

Run the cells that:

Initialize a NetworkX graph G.

Add edges between reviews based on:

Same user over time.

Same item with similar ratings.

Same item in the same month.

Optionally run the degree distribution plot cell to visualize node degrees.

Node2Vec + KMeans (Unsupervised Baseline)

Run the cells that:

Create a smaller subgraph G_n2v.

Train Node2Vec on G_n2v.

Extract node embeddings.

Apply KMeans clustering to the embeddings.

Compute fraud rates per cluster and basic metrics.

Supervised Models (Baseline and Others)

Run the cells that train and evaluate:

Logistic Regression (baseline model).

Random Forest classifier.

MLP (neural network).

Each model cell will print ROC-AUC and a classification report on the test set.

User–User Graph and Community Detection (Optional but Included)

Run the cells that:

Build a sampled user–user graph.

Run a community detection algorithm (label propagation) on this graph.

Map community IDs back to users and reviews.

Compute fraud ratio per user community.

Suspicious Review Scoring and Top-N Results

Run the cells that:

Use the MLP (or best performing model) to score all reviews with fraud_score_mlp.

Display the top-N most suspicious reviews sorted by this score.

============================================================
6. Common Issues and How to Avoid Them
FileNotFoundError for amazon_reviews.csv

Cause: CSV_PATH is incorrect or file not present.

Fix:

Make sure amazon_reviews.csv is in the project folder or at the path you set.

Update CSV_PATH accordingly and re-run the data loading cells.

ModuleNotFoundError (for example: node2vec, networkx, sklearn)

Cause: Missing packages in the active environment.

Fix:

Install the required packages in the gnn-env environment using the commands in Section 2.

Restart the notebook kernel and run all cells again from the top.

Memory or Runtime Issues

Cause: Very large graphs or too many rows.

Fix:

Keep the default subset size of around 250,000 rows.

Use the provided subgraph for Node2Vec (already implemented in the notebook).

Avoid increasing the Node2Vec dimensions or number of walks significantly.

Kernel Crashes or Freezes

Cause: Not enough system memory.

Fix:

Close other heavy applications.

Do not increase the dataset size or Node2Vec/graph parameters beyond what is already set.

============================================================
7. How to Verify Successful Execution
You can consider the run successful if:

The loading step prints a shape similar to:

text
Shape after loading: (250000, 14)
The processed dataframe shows additional columns like:

user_idx, item_idx, suspicion_score, isfraud, and engineered time and count features.

The graph construction cells print node and edge counts for the review graph and the Node2Vec subgraph.

The supervised model cells print ROC-AUC values and classification reports for:

Logistic Regression

Random Forest

MLP

The final cells display a table of top suspicious reviews with their fraud_score_mlp values.

If all these steps complete without errors, you have arranged the files correctly and executed the code as intended.