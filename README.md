# Stellar clustering

How much does a clustering result change when the same categorical data is encoded differently? This study explores 240 stellar observations using temperature, luminosity, radius, absolute magnitude, colour and spectral class.

[Explore the notebook](clustering.ipynb) · [Inspect the dataset](stars_data.csv)

## What the notebook shows

The analysis implements K-means from scratch and then compares scikit-learn models under ordinal and one-hot encoding. The table reports silhouette scores from the saved notebook outputs, rounded to three decimals.

| Experiment | Ordinal | One-hot |
| --- | ---: | ---: |
| K-means | 0.663 (6 clusters) | 0.642 (4 clusters) |
| DBSCAN | 0.347 | 0.648 |

DBSCAN's two runs use different neighbourhood parameters. The change in score cannot be attributed to encoding alone. The silhouette calculation also includes the noise label. These scores describe separation in feature space, not agreement with a known stellar taxonomy.

## Reproduce the analysis

From the repository root, in a Python virtual environment, run

```bash
python -m pip install -r requirements.txt
python -m jupyterlab clustering.ipynb
```

Keep the CSV beside the notebook. Run the cells in order and compare the results in sections 4.2 and 4.3. The original analysis and commentary are in Spanish.
