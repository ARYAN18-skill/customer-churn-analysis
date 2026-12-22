# customer-churn-analysis
Customer Churn Analysis and Prediction using Python, Pandas, Scikit-learn, SMOTE, Logistic Regression and Random Forest.


# Customer Churn Analysis & Prediction

This project focuses on analyzing customer churn data and building machine learning models to predict which customers are likely to leave a service.

I used the Telco Customer Churn dataset to explore customer behaviour, understand the factors related to churn and compare different classification models.

## What I Worked On

- Explored the dataset to understand customer information and churn distribution.
- Cleaned the data and handled missing or inconsistent values.
- Performed exploratory data analysis (EDA) to identify patterns in customer churn.
- Converted categorical features into a format suitable for machine learning.
- Used SMOTE to handle the imbalance between churned and non-churned customers.
- Trained and compared Logistic Regression and Random Forest models.
- Evaluated the models using accuracy, precision, recall, F1-score, confusion matrix and ROC-AUC.
- Used predicted probabilities to group customers into different churn-risk categories.

## Tools & Libraries

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Google Colab / Jupyter Notebook

## Model Results

I trained two classification models and compared their performance.

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 73.2% | 83.4% |
| Random Forest | 78.2% | 81.9% |

Random Forest achieved better accuracy, while Logistic Regression performed better in terms of ROC-AUC. This gave me an opportunity to compare the models using more than just accuracy.

## Dataset

The project uses the Telco Customer Churn dataset.

- Total records after cleaning: 7,032
- Input features before encoding: 20
- Target variable: Churn

The dataset contains information about customer tenure, subscribed services, contracts, payment methods and customer churn status.

The CSV file needs to be uploaded when running the notebook in Google Colab.

## Running the Project

1. Clone or download this repository.
2. Open `Customer_churn.ipynb` in Google Colab or Jupyter Notebook.
3. Install the required libraries if they are not already available.
4. Run the notebook cells in order.
5. Upload the Telco Customer Churn CSV file when prompted.

## What I Learned

Through this project, I got practical experience with data cleaning, exploratory data analysis, handling imbalanced datasets and training classification models. I also learned why comparing multiple evaluation metrics is important when working with classification problems, especially when the target classes are imbalanced.

## Author

**Aryan Verma**

B.Tech CSE (AI/ML)  
Jaypee University of Information Technology

[GitHub Profile](https://github.com/ARYAN18-skill)
