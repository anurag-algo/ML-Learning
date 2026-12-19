# Machine Learning Learning Journey

A hands-on collection of study notes, Jupyter notebooks, datasets, and a small saved-model example. Use the notes to learn the concepts, then run the notebooks and work through the datasets to put each idea into practice.

## Learning flow

```mermaid
flowchart TD
    A[Start with statistics] --> B[Build Python data skills]
    B --> C[Explore and visualize data]
    C --> D[Clean and prepare data]
    D --> E[Learn supervised learning]
    E --> F[Evaluate and improve models]
    F --> G[Learn unsupervised learning]
    F --> H[Save a trained model]
    H --> I[Try the heart-disease prediction example]
    G --> J[Continue with new datasets and projects]
    I --> J

    A --- A1[Statistics notes and tests]
    B --- B1[NumPy and Pandas notebooks]
    C --- C1[Visualization notebooks and IPL project]
    D --- D1[EDA, cleaning, preprocessing and project notebooks]
    E --- E1[Linear regression and classification]
    F --- F1[Hyperparameter tuning and ensembles]
    G --- G1[K-Means, DBSCAN and PCA]
```

## Suggested study path

| Stage | Learn and practice | Materials in this repository |
|---|---|---|
| 1. Statistics | Descriptive statistics, outliers, hypothesis tests and interpreting results | [Statistics](Statistics/), [Statistics for Machine Learning revision notes](<Statistics for Machine Learning  Revision Notes.pdf>) |
| 2. Python data tools | Arrays, Series, DataFrames, filtering, grouping, joins and pivot tables | [NumPy](Numpy/), [Pandas](Pandas/) |
| 3. Visualization | Matplotlib, Seaborn plots and communicating patterns | [Data Visualization](<Data Visualization/>), including the IPL project |
| 4. EDA and preparation | Inspect data, handle issues, encode features and prepare inputs | [EDA, Cleaning and Preprocessing](EDA_Cleaning_Preprocessing/), [EDA and preprocessing notes](<EDA+Cleaning+Preproccessing.pdf>) |
| 5. Supervised learning | Start with regression, then classification algorithms and evaluation | [Linear Regression](<Linear Regression/>), [regression notes](<Linear Regression.pdf>), [Classification Algorithms](Classification_Algorithms/), [classification notes](<Classification(LR_KNN_DT_NB_SVM).pdf>) |
| 6. Model improvement | Compare models, tune hyperparameters and explore ensembles | [Model Tuning](Model_Tuning/), [tuning and ensemble notes](<Model Tuning & Ensemble Learning.pdf>) |
| 7. Unsupervised learning | Explore clustering and dimensionality reduction | [Unsupervised Learning](Unsupervised_learning/), [unsupervised learning notes](<Unsupervised Learning — Complete Study Notes.pdf>) |
| 8. End-to-end practice | Follow the heart-disease example and inspect its saved model artifacts | [Heart disease prediction](<Ready_to_deploy_models/Heart_desease_prediction/>) |

The order is a recommendation, not a requirement. Revisit statistics and data preparation as needed while learning algorithms.

## How to study each topic

1. Read the matching notes or the notebook's introductory material.
2. Open the notebook and run its cells from top to bottom.
3. Inspect the dataset and explain what each transformation or plot tells you.
4. Change a parameter, feature, or visualization and compare the result.
5. For modeling notebooks, compare results using appropriate metrics and keep a final test set separate from model selection.
6. Write down questions and revisit the relevant notes before moving on.

## Set up the notebooks

Install Python and Jupyter Notebook or JupyterLab. From the repository root, create and activate a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyter numpy pandas matplotlib seaborn scipy scikit-learn
jupyter lab
```

The Plotly/Cufflinks visualization notebook may also need its optional packages:

```powershell
python -m pip install plotly cufflinks
```

In Jupyter, open a notebook in the relevant topic folder. Some notebooks use datasets stored beside them, so run them from their existing folder structure. This repository does not currently define a pinned dependency file; package requirements may vary between notebooks.

## End-to-end machine learning workflow

Use this workflow when turning a dataset into a model. Keep preprocessing and model selection inside the training process to avoid leaking information from the test set.

```mermaid
flowchart LR
    A[Define the question] --> B[Load data]
    B --> C[Inspect and explore]
    C --> D[Clean and prepare features]
    D --> E[Split into training and test sets]
    E --> F[Fit preprocessing on training data]
    F --> G[Train a baseline model]
    G --> H[Validate and tune with training data]
    H --> I{Meets the goal?}
    I -- No --> C
    I -- Yes --> J[Evaluate once on held-out test data]
    J --> K[Save model and preprocessing]
    K --> L[Use the same preprocessing at prediction time]
    L --> M[Monitor predictions and revisit with new data]
```

### Heart-disease example

The [heart-disease prediction folder](<Ready_to_deploy_models/Heart_desease_prediction/>) contains a notebook and dataset, plus `KNN_heart.pkl`, `scaler.pkl`, and `columns.pkl`. These are saved artifacts from the example; the repository does not include a separate application or prediction API. Use the notebook to understand how the model and preprocessing were created before using the artifacts. Only load pickle files you trust, since loading an untrusted pickle can execute code.

## Repository map

- `Statistics/` and the statistics PDF: statistical foundations and tests.
- `Numpy/` and `Pandas/`: core data manipulation practice.
- `Data Visualization/`: plotting exercises and the IPL project.
- `EDA_Cleaning_Preprocessing/`: exploration and preparation projects with CSV datasets.
- `Linear Regression/` and `Classification_Algorithms/`: supervised learning practice.
- `Model_Tuning/`: hyperparameter search and ensemble learning.
- `Unsupervised_learning/`: clustering and PCA practice.
- `Ready_to_deploy_models/`: the heart-disease model example and saved artifacts.

