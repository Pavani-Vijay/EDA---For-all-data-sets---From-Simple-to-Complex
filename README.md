# EDA---For-all-data-sets---From-Simple-to-Complex
A complete guide to performing Exploratory Data Analysis (EDA) across all types of data: tabular, time series, NLP, image, sensor, geospatial, and more.

## 🚀 Covered Data Types

| # | Data Type / Scenario              | Key Focus Area                             | Example Dataset |
|--:|:----------------------------------|:--------------------------------------------|:----------------|
| 1 | Simple Tabular Data               | Nulls, Distributions, Outliers              | Titanic, Iris   |
| 2 | Complex Tabular (High Dim)        | Correlation, PCA, Redundancy                | Customer Churn  |
| 3 | Time Series                       | Trends, Seasonality, Rolling Stats          | Stock, Weather  |
| 4 | Text Data (NLP)                   | Word clouds, TF-IDF, Sentiment              | Tweets, Reviews |
| 5 | Image Data (CV)                   | Shapes, Intensities, Augmentations          | MNIST, CIFAR    |
| 6 | Sensor / IoT Data                 | Signal noise, Gaps, Resampling              | Accelerometers  |
| 7 | Geospatial Data                   | Lat/Lon, Clustering, Heatmaps               | Uber pickups    |
| 8 | Categorical-heavy Data            | Cardinality, Encoding                       | Job titles      |
| 9 | Imbalanced Classification         | Class weights, Sampling                     | Fraud detection |
|10 | Multi-label Classification        | Label correlation, Binarization             | News tagging    |
|11 | Sparse Data (Recommenders)        | Matrix coverage, Cold starts                | Movie ratings   |
|12 | Streaming / Real-Time             | Sliding windows, Latency checks             | Server logs     |

---

## 📦 Tools & Libraries Used

- `pandas`, `numpy`, `matplotlib`, `seaborn`
- `sklearn`, `nltk`, `spacy`, `wordcloud`
- `OpenCV`, `PIL`, `geopandas`, `folium`
- `statsmodels`, `imbalanced-learn`, `scipy`

---

## 🧪 Usage

Explore the `notebooks/` directory for hands-on Jupyter notebooks:
```bash
notebooks/
├── 01_Tabular_Simple.ipynb
├── 02_Tabular_Complex.ipynb
├── 03_TimeSeries_EDA.ipynb
├── 04_Text_EDA.ipynb
├── 05_Image_EDA.ipynb
├── 06_IoT_EDA.ipynb
├── 07_Geospatial_EDA.ipynb
├── 08_Imbalanced_EDA.ipynb
...
