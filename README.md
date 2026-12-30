# Network Intrusion Detection System (NIDS)

A beginner-friendly machine learning project that reads network traffic records and marks each one as **Looks benign** or **Suspicious**. It includes a small Streamlit web app for checking CSV files.

> **Note:** This is an offline student project. It does not monitor live traffic or block attacks, and it should not be used to protect a real network.

## Features

- Cleans the data and removes duplicate rows
- Drops columns that could mislead the model, such as row numbers
- Compares a baseline, logistic regression and a random forest
- Reports precision, recall, F1-score, false alarms and results for each attack type
- Web app with CSV upload, an editable table and an adjustable cut-off
- Clear error message when an uploaded file has missing columns

## How it works

```mermaid
flowchart TD
    A[UNSW-NB15 CSV files] --> B[Clean and remove duplicates]
    B --> C[Split into train, validation and test]
    C --> D[Train three models]
    D --> E[Choose the cut-off on validation data]
    E --> F[Test the random forest]
    F --> G[Save the model]
    G --> H[Streamlit app]
    I[Uploaded CSV] --> H
    H --> J[Score and verdict]
```

## Results

Random forest on 55,945 test rows, after removing duplicates:

| Measure | Result |
| --- | --- |
| Recall (attacks caught) | 91.9% |
| Precision (alerts that were real) | 78.7% |
| F1-score | 0.848 |
| False-alarm rate | 15.8% |

| | Predicted benign | Predicted attack |
| --- | --- | --- |
| **Really benign** | 28,794 | 5,412 |
| **Really attack** | 1,760 | 19,979 |

Results may differ slightly with other library versions.

## Dataset

This project uses [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset), created by UNSW Canberra. It contains normal traffic and nine types of attack.

The dataset is not included in this repository. Download these two files from the official page and put them in the same folder as the notebook:

- `UNSW_NB15_training-set.csv` (175,341 rows)
- `UNSW_NB15_testing-set.csv` (82,332 rows)

The dataset is free for academic research. Commercial use needs the authors' permission.

## Getting started

You need Python 3 and Jupyter Notebook or VS Code.

1. Download or clone this repository.
2. Add the two dataset files to the project folder.
3. Open `nids_project.ipynb`.
4. Run all the cells from top to bottom. The first cell installs the libraries.
5. Open `http://localhost:8501` in your browser.
6. Upload `sample_flows.csv`, which the notebook creates for you.

The last cell keeps running while the app is open. Stop the cell to close the app.

### Google Colab

Upload the two dataset files to Colab first. The `localhost` link does not work there, so replace the last cell with:

```python
import subprocess, sys, time
from google.colab import output

app = subprocess.Popen([
    sys.executable, "-m", "streamlit", "run", "app.py",
    "--server.headless", "true", "--server.address", "localhost",
    "--server.enableCORS", "false", "--server.enableXsrfProtection", "false"])
time.sleep(10)
output.serve_kernel_port_as_window(8501)
```

Then open the link that the cell prints.

## Files

| File | Purpose |
| --- | --- |
| `nids_project.ipynb` | All the source code |
| `README.md` | Project information |

Running the notebook also creates these files:

| File | Purpose |
| --- | --- |
| `checker.py` | Checks uploaded CSV files |
| `app.py` | The web app |
| `nids_model.joblib` | The trained model |
| `sample_flows.csv` | 100 test rows for trying the app |

Joblib files can run code when opened, so only open a model file that you created yourself.

## Built with

Python, pandas, NumPy, scikit-learn, Matplotlib and Streamlit

## Limitations

- About 16% of normal traffic is wrongly flagged, which is too high for real use.
- Fuzzers attacks are the hardest to detect. About 69% are caught.
- The data comes from a lab and was released in 2015, so real traffic may give worse results.
- New types of attack have not been tested.
- "Looks benign" does not mean that traffic is safe.

## Future improvements

- Reduce false alarms
- Test the model on a newer dataset
- Compare more models

## Team

| Member | Work |
| --- | --- |
| Person 1 | Data loading, cleaning, splitting, preparation and file checker |
| Person 2 | Model training, evaluation, model saving and web app |

## Citation

N. Moustafa and J. Slay, "UNSW-NB15: a comprehensive data set for network intrusion detection systems (UNSW-NB15 network data set)," *Military Communications and Information Systems Conference (MilCIS)*, IEEE, 2015.
