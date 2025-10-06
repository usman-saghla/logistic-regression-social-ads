## Logistic Regression — Social Network Ads

This repository contains a Jupyter Notebook that walks through a Logistic Regression example using the `Social_Network_Ads.csv` dataset. The notebook implements data preprocessing, model training, evaluation, and visualization for a binary classification task (predicting whether a user purchased a product).

## Files

- `logistic_regression.ipynb` — main Jupyter Notebook with step-by-step code and explanations.
- `Social_Network_Ads.csv` — dataset used by the notebook.

## Dataset

The dataset `Social_Network_Ads.csv` typically contains columns such as Age, EstimatedSalary, Gender, and Purchased (target). The notebook reads this CSV directly from the project root.

## Quick start (Windows PowerShell)

1. Install Python 3.8+ (if not installed).
2. (Optional but recommended) Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install common data science packages (if you don't already have them):

```powershell
pip install --upgrade pip
pip install numpy pandas matplotlib scikit-learn seaborn jupyter
```

4. Open the notebook in Jupyter or VS Code:

- To start Jupyter Notebook/Lab:

```powershell
jupyter notebook
```

- Or open the workspace folder in VS Code and open `logistic_regression.ipynb` directly.

## What the notebook demonstrates

- Loading and inspecting the dataset
- Handling categorical variables and feature scaling
- Splitting data into training and test sets
- Training a Logistic Regression classifier (scikit-learn)
- Evaluating the model with confusion matrix, accuracy, and visualization of decision boundaries

## Recommended dependencies

- Python 3.8 or later
- numpy
- pandas
- matplotlib
- seaborn (optional, for nicer plots)
- scikit-learn
- jupyter

You can pin versions by creating a `requirements.txt` with the packages above. Example:

```
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

## Notes

- If the notebook cannot find `Social_Network_Ads.csv`, ensure it's in the same folder as `logistic_regression.ipynb` or update the notebook's path accordingly.
- This repository is intended for learning and demonstration. It contains minimal preprocessing and is not production-ready.

## License & Contact

This repository does not include an explicit license; add one if you plan to publish. For questions, open an issue or contact the project owner.
