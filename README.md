# Linear-Regression---Ames-Housing-Price-Prediction
This project uses multiple linear regression to predict house sale prices in Ames, Iowa.

## Project Overview
This project uses multiple linear regression to predict house sale prices in Ames, Iowa. By analyzing various housing features such as living area size, garage area, overall quality, and construction year, we build predictive models that provide valuable insights for real estate agents, property investors, and homeowners to make informed decisions about property values and pricing strategies.

## Features
- Comprehensive exploratory data analysis (EDA)
- Data cleaning and preprocessing
- Feature relationship visualization
- Multiple linear regression modeling
- Model performance evaluation (MSE, RMSE, R²)
- Error and residual plot analysis
- Coefficient interpretation for real-world insights
- Optional: Enhanced model with additional predictors

## Technologies Used
- **Python 3.8+**
- **pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **scikit-learn** - Machine learning algorithms and metrics
- **matplotlib** - Data visualization
- **seaborn** - Statistical data visualization
- **Jupyter Notebook** - Interactive development

## Dataset Information

### Ames Housing Dataset
The dataset contains detailed information about residential properties in Ames, Iowa.

**Key Features Used**:

**Baseline Model**:
- `Gr_Liv_Area`: Above grade (ground) living area in square feet
- `Garage_Area`: Size of garage in square feet
- `SalePrice`: Sale price of the house (target variable)

**Enhanced Model** (Optional Challenge):
- `Overall_Qual`: Overall material and finish quality (1-10 scale)
- `Total_Bsmt_SF`: Total basement area in square feet
- `Year_Built`: Original construction date
- `Full_Bath`: Number of full bathrooms
- `Fireplaces`: Number of fireplaces
- Plus all baseline features

## Project Workflow

### Phase 1: Data Loading & Cleaning
1. Load the ames.csv dataset
2. Inspect data structure and quality
3. Handle missing values
4. Remove outliers if necessary
5. Ensure data types are appropriate

### Phase 2: Exploratory Data Analysis (EDA)
1. **Distribution Analysis**:
   - Visualize distribution of SalePrice (dependent variable)
   - Examine distributions of independent variables
   - Check for skewness and outliers

2. **Correlation Analysis**:
   - Create correlation matrix
   - Identify relationships between features
   - Visualize with heatmap

3. **Relationship Plots**:
   - Scatter plots of independent variables vs. SalePrice
   - Identify linear relationships
   - Detect potential patterns or trends

### Phase 3: Data Preparation
1. Split dataset into features (X) and target (y)
2. Select independent variables:
   - Gr_Liv_Area
   - Garage_Area
3. Train-test split (75% train, 25% test)

### Phase 4: Model Building
1. **Initialize** multiple linear regression model
2. **Train** on training set
3. **Extract** intercept and coefficients
4. **Interpret** model parameters

### Phase 5: Model Evaluation
1. **Generate predictions** on test set
2. **Calculate metrics**:
   - Mean Squared Error (MSE)
   - Root Mean Squared Error (RMSE)
   - R² Score (coefficient of determination)
3. **Create error plot**: Predicted vs. actual values
4. **Analyze residuals**: Check for patterns

### Phase 6: Interpretation & Insights
1. Interpret coefficients in context
2. Summarize key findings
3. Provide recommendations for stakeholders

## Results

### Baseline Model Performance

**Model Equation**:
```
SalePrice = β₀ + β₁(Gr_Liv_Area) + β₂(Garage_Area)
```

**Coefficients**:
- **Intercept (β₀)**: $[-5059.45]
- **Gr_Liv_Area (β₁)**: $[78.69] per sq ft
- **Garage_Area (β₂)**: $[141.15] per sq ft

**Performance Metrics**:
- **MSE**: [2634371879.69]
- **RMSE**: $[51326.13]
- **R² Score**: [0.64]

**Interpretation**:
These coefficients highlight the significant impact of both features on the Sale Price of homes in the Ames dataset. Sales price is more sensitive to changes in ground living area than garage area, as indicated by the larger coefficient. Based upon the median value predictions, ground living area has a more significant impact on sale price compared to garage area.
- For every 1 square foot increase in living area, the sale price increases by $78.69
- For every 1 square foot increase in garage area, the sale price increases by $141.15
- The model explains 63.86% of the variance in sale prices

## Key Learnings
- Living area is typically the strongest predictor of house prices
- Multiple features provide better predictions than single features
- Residual analysis reveals model strengths and weaknesses
- Coefficient interpretation provides actionable business insights
- Model simplicity aids in stakeholder communication

## Author
Patrick Geisinger

## License
This project is part of the Arizona State University bootcamp curriculum.

## Acknowledgments
- Arizona State University for the project guidelines
- Dean De Cock for the Ames Housing dataset
- scikit-learn community for excellent documentation
