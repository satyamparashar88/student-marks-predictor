# Student Marks Predictor 📚

A beginner-friendly Machine Learning project that predicts a student's exam marks based on the number of hours they study using **Linear Regression**.

## 🎯 Project Overview

The objective of this project is to understand how study hours relate to exam performance and build a simple predictive model using Python and Scikit-learn.

The project covers the basic Machine Learning workflow, from generating a dataset to training, evaluating, and testing a model with a new prediction.

## 📊 Dataset

- **Dataset type:** Synthetic (programmatically generated)
- **Total observations:** 100
- **Features:**
  - `Study_Hours`: Number of hours spent studying.
  - `Marks`: Exam marks.
- **Missing values:** None.

The dataset was generated using a mathematical relationship between study hours and marks, with random noise added to simulate variation.

## ⚙️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## 🔍 Project Workflow

1. Imported the required Python libraries.
2. Generated a synthetic dataset containing 100 observations.
3. Explored the dataset using summary statistics and missing-value checks.
4. Visualized the relationship between study hours and exam marks.
5. Split the dataset into 80% training and 20% testing data.
6. Trained a Linear Regression model.
7. Evaluated the model using MAE, RMSE, and R².
8. Compared actual marks with predicted marks.
9. Tested the model using a new student's study hours.

## 📈 Model Performance

The Linear Regression model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 2.94 |
| Root Mean Squared Error (RMSE) | 4.05 |
| R² Score | 0.964 |

These results describe performance on the generated test dataset. They should not be interpreted as proof of real-world student performance prediction accuracy.

## 🧪 Sample Prediction

The model was tested with a new input:

- Study hours: 6.999
- Predicted marks: 78.21

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/satyamparashar88/student-marks-predictor.git
   ```

2. Open the project folder:

   ```bash
   cd student-marks-predictor
   ```

3. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib scikit-learn
   ```

4. Open `student_marks_predictor.ipynb` using Google Colab or Jupyter Notebook.

5. Run all cells.

## ⚠️ Limitations

- The dataset is synthetic, not collected from real students.
- The model uses only one feature: study hours.
- Real academic performance depends on several factors beyond study duration.
- The model is an educational demonstration, not a validated student assessment tool.

## 👨‍💻 Author

**Satyam Parashar**

GitHub: [@satyamparashar88](https://github.com/satyamparashar88)
