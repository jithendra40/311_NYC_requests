# NYC 311 Service Requests - Complaint Type & Borough Prediction

A machine learning project that predicts complaint types and boroughs for NYC 311 service requests using temporal, text, and location features.

## 📊 Project Overview

This project analyzes NYC 311 service request data to build predictive models that can:
- **Predict Complaint Type** based on when and how complaints are submitted
- **Predict Borough** where complaints are likely to occur
- Provide insights into complaint patterns across NYC

## 🎯 Key Results

- **Complaint Type Prediction Accuracy**: ~70%
- **Borough Prediction Accuracy**: ~50%
- **Features Used**: 8 strategic features (temporal, text, location)
- **Model**: Random Forest Classifier with optimized parameters

## 📁 Project Structure
311_NYC/
├── 311_learn.ipynb          # Main analysis notebook
├── 311_practice.ipynb        # Practice notebook
├── 311_Service_Requests.csv  # Dataset (NYC Open Data)
├── README.md                 # This file

## 🚀 Quick Start

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Running the Analysis
1. Clone this repository
2. Open `311_learn.ipynb` in Jupyter Notebook
3. Run all cells to see the complete analysis
4. Use the prediction function for new data

### Making Predictions
```python
# Example usage
predicted_complaint, predicted_borough = improved_predict(
    created_date="2023-06-15 14:30:00",
    descriptor="Loud music from apartment",
    incident_zip="10001"
)
```

## 🔍 Data Analysis Process

### 1. Data Loading & Cleaning
- Loaded NYC 311 service requests dataset
- Removed unnecessary columns (25+ columns dropped)
- Handled missing values and duplicates
- Renamed columns for consistency

### 2. Feature Engineering
Created 8 strategic features:

**Temporal Features:**
- `Hour` - Hour of day (0-23)
- `DayOfWeek` - Day of week (0-6)
- `Month` - Month of year (1-12)
- `IsWeekend` - Weekend indicator (0/1)
- `IsBusinessHours` - Business hours indicator (0/1)

**Text Features:**
- `Descriptor_Length` - Length of complaint description
- `Descriptor_Word_Count` - Number of words in description

**Location Features:**
- `Has_Zip` - ZIP code availability indicator (0/1)

### 3. Model Development
- **Algorithm**: Random Forest Classifier
- **Parameters**: 50 trees, max depth 10, regularization parameters
- **Complaint Types**: Top 15 most frequent types
- **Boroughs**: All 5 NYC boroughs

### 4. Model Evaluation
- Train/test split (80/20)
- Accuracy metrics
- Feature importance analysis
- Confusion matrices

## 📈 Key Insights

### Most Important Features
1. **Hour** - Time of day significantly affects complaint patterns
2. **Descriptor_Length** - Longer descriptions indicate different complaint types
3. **DayOfWeek** - Weekday vs weekend patterns vary

### Top Complaint Types
1. Noise - Residential
2. Heat/Hot Water
3. Street Condition
4. Blocked Driveway
5. Water System

### Borough Distribution
- Brooklyn: Highest complaint volume
- Manhattan: Second highest
- Queens: Third highest
- Bronx: Fourth highest
- Staten Island: Lowest volume

### Feature Engineering Pipeline
1. Date parsing and temporal extraction
2. Text analysis (length, word count)
3. Location feature creation
4. Missing value handling

### Performance Optimization
- Stratified sampling for large datasets
- Memory-efficient parameter tuning
- Feature selection based on importance

## 📊 Visualizations

The notebook includes comprehensive visualizations:
- Complaint type distribution charts
- Borough distribution analysis
- Feature importance plots
- Model performance comparisons
- Confusion matrices

**NYC 311 Service Requests Dataset**
- Source: [NYC Open Data]
- Description: All 311 service requests from April 2025 to June 2025
- The Dataset contains 586,600 rows and 45 columns

## 🎯 Use Cases
1. **City Planning**: Predict complaint hotspots for resource allocation
2. **Resource Management**: Anticipate complaint types by time/location
3. **Service Optimization**: Improve response times based on patterns
4. **Policy Making**: Data-driven decisions for city services

## 🔧 Future Improvements
- **Text Analysis**: Implement TF-IDF or word embeddings
- **Ensemble Methods**: Try XGBoost or LightGBM
- **Location Features**: Add coordinate-based features
- **Time Series**: Analyze temporal trends and seasonality
- **Hyperparameter Tuning**: Grid search for optimal parameters

## 📝 Methodology

1. **Data Preprocessing**: Cleaning and feature extraction
2. **Exploratory Analysis**: Understanding data patterns
3. **Feature Engineering**: Creating predictive features
4. **Model Training**: Random Forest with optimization
5. **Evaluation**: Accuracy metrics and feature importance
6. **Deployment**: Prediction function for new data

## 🤝 Contributing
Feel free to contribute to this project by:
- Adding new features
- Improving model performance
- Enhancing visualizations
- Optimizing code efficiency


- NYC Open Data for providing the dataset
- Scikit-learn community for machine learning tools
- Pandas and NumPy for data manipulation
- Matplotlib and Seaborn for visualizations

This project demonstrates practical machine learning skills including data preprocessing, feature engineering, model training, and evaluation using real-world NYC 311 data.
