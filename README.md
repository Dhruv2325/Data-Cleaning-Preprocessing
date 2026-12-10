# Task 1: Data Cleaning and Preprocessing

### Objective
The objective of this project is to learn how to clean and prepare raw datasets for Machine Learning.

### Dataset
**Titanic Dataset**

The dataset contains passenger information, including age, gender, passenger class, fare and survival status.

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### Tasks Performed

1. **Data Exploration**
   - Loaded the Titanic dataset.
   - Examined rows, columns and data types.
   - Identified missing values and duplicates.

2. **Missing Value Handling**
   - Used median imputation for Age.
   - Used mode imputation for Embarked.
   - Removed the Cabin column for this exercise.

3. **Categorical Encoding**
   - Applied Label Encoding to Sex.
   - Applied One-Hot Encoding to Embarked.

4. **Feature Scaling**
   - Applied Min-Max Normalization.
   - Applied Standardization using StandardScaler.

5. **Outlier Detection**
   - Visualized outliers using boxplots.
   - Applied the IQR method.
   - Demonstrated outlier removal on the Fare column.

### Project Structure

```text
Task-1-Data-Cleaning-Preprocessing/
├── dataset/
├── notebooks/
├── outputs/
├── README.md
├── requirements.txt
└── .gitignore
```

### How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `notebooks/data_preprocessing.ipynb` and execute the cells.

### Learning Outcomes

- Data cleaning and preprocessing.
- Handling missing values.
- Categorical encoding.
- Feature scaling.
- Outlier detection and treatment.
