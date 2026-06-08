# House Price Prediction using Linear Regression

This project is part of my **SkillCraft Technology Machine Learning Internship (Task 1)**.  
The goal of this project is to build a **Linear Regression model** to predict house prices using important housing features from the **Ames Housing Dataset**.

## Objective

The objective of this project is to predict the **SalePrice** of houses based on selected features such as living area, number of bedrooms, number of bathrooms, garage area, and overall quality.

## Dataset

- **Dataset Name:** Ames Housing Dataset  
- **Source:** Kaggle - House Prices: Advanced Regression Techniques [web:89]  
- **Target Variable:** `SalePrice` 
### Features Used

- `GrLivArea` - Above ground living area square feet 
- `BedroomAbvGr` - Number of bedrooms above basement level  
- `FullBath` - Number of full bathrooms above grade 
- `GarageArea` - Size of garage in square feet   
- `OverallQual` - Overall material and finish quality 

## Project Workflow

1. Loaded the dataset using pandas.
2. Selected useful numerical features for prediction.
3. Removed missing values only from the selected columns to avoid losing the full dataset.
4. Performed Exploratory Data Analysis (EDA) using summary statistics and visualizations.
5. Split the data into training and testing sets using `train_test_split`.
6. Trained a **Linear Regression** model using scikit-learn.
7. Evaluated the model using RMSE and R² score.

## Visualizations Used

- Pairplot for understanding relationships between features.
- Correlation heatmap for checking feature correlation with house prices.
- Histogram of `SalePrice` to understand price distribution.
- Scatter plot of `GrLivArea` vs `SalePrice` to observe linear trend.
- Actual vs Predicted plot to evaluate prediction quality.
- Residual plot to analyze model errors.

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

## Files in this Repository

- `ML_1.ipynb` - Jupyter Notebook containing full project code  
- `README.md` - Project documentation  
- `requirements.txt` - Required Python libraries (optional if you add it)  

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/SCT_ML_1.git
   ```

2. Move into the project folder:
   ```bash
   cd SCT_ML_1
   ```

3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

4. Open the notebook:
   ```bash
   jupyter notebook
   ```

5. Run `ML_1.ipynb`.

## Learning Outcomes

Through this project, the following concepts were revised and applied:

- Data cleaning and handling missing values  
- Feature selection  
- Exploratory Data Analysis (EDA)  
- Multiple Linear Regression  
- Model evaluation using RMSE and R²  
- Interpretation of regression results  

## Conclusion

This project demonstrates a basic machine learning workflow for solving a regression problem using linear regression.  
It also helped strengthen understanding of data preprocessing, visualization, model training, and performance evaluation.[web:130][web:132][web:133]

## Author

**Rajan Garudkar**  
Machine Learning Intern - SkillCraft Technology
