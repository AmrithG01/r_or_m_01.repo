# Rock or Mine Classification - Logistic Regression

This project builds a Machine Learning model using Logistic Regression to classify sonar returns as either a Rock (R) or a Mine (M).

## Dataset
The dataset (`Sonar.csv`) contains 208 observations, each with 60 numerical features. Each feature represents the energy within a particular frequency band, integrated over a certain period of time. The target variable is the 61st column, containing 'R' if the object is a rock and 'M' if it is a mine (metal cylinder).

## Project Files
- `tutorial.ipynb`: Jupyter Notebook containing the data exploration, preprocessing, model training, and evaluation.
- `Sonar.csv`: The dataset used for training and testing the model.

## Model Details
We use a **Logistic Regression** model from `scikit-learn`. The data is split into 90% training and 10% testing.

### Performance
- **Training Accuracy**: ~83.4%
- **Test Accuracy**: ~76.2%

## Prerequisites
The project requires the following Python libraries:
- `numpy`
- `pandas`
- `scikit-learn`
- `jupyter` (to run the notebook)

You can install all dependencies using the provided requirements file:
```bash
pip install -r requirements.txt
```

## How to Run
1. Clone this repository to your local machine.
2. Install the required dependencies.
3. Open `tutorial.ipynb` in Jupyter Notebook or Google Colab to view the code and execute the cells.
