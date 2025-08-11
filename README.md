# Mavericks_WWT_Submission

## Wings R Us - Cart Recommendation Engine
### Overview
This project contains the code and documentation for a recommendation system designed to predict the next item a customer will add to their cart. The solution is a hybrid model that leverages both statistical co-occurrence and a powerful XGBoost ranking model to provide personalized, context-aware recommendations.

### Methodology
Our approach is a two-stage "Candidate Generation & Ranking" system:

Candidate Generation: We first analyze all historical orders to build a co-occurrence matrix. This allows us to quickly generate a list of statistically relevant candidate items based on the current items in a customer's cart.

Ranking: We then use a trained XGBoost model to rank these candidates. The ranker uses a rich feature set, including the customer's type, store number, and the prices/quantities of items already in the cart, to predict the best possible recommendation for that specific order.

### How to Run
1. Prerequisites: Ensure you have Python 3 installed along with the packages listed in requirements.txt. You can install them using the command: pip install -r requirements.txt.

2. Required Files: Place the following files in the same directory as the Jupyter Notebook:

train_data_merged.csv: This file has extra CUSTOMER_TYPE column

test_data_question.csv

3. Execution: Open and run the hybrid_model_notebook.ipynb file from top to bottom. The notebook is divided into sequential cells that will:

    Load and prepare the data.
    
    Build the co-occurrence model.
    
    Create the training data for the ranker.
    
    Train the XGBoost model.
    
    Generate predictions on the test data.

### Output: 
The script will produce a file named final_predictions.csv, which contains the top 3 recommendations for each order in the test set. The generated 3 columns were used in original test_data_question.csv to create answer file.
