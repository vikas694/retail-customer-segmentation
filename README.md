# Retail Customer Segmentation

This project groups customers of an online retailer based on how recently they bought something, how often they ordered, and how much they spent. It uses Pandas, scikit-learn, and one Jupyter notebook that explains each step alongside the code.

## How it works

1. **Clean invoice lines.** Keep positive purchases with a usable customer ID, invoice number, and date. Exclude cancellations.
2. **Build one row per customer.** Recency measures days since the last purchase. Frequency counts distinct invoices. Monetary value sums recorded positive purchase value in GBP.
3. **Prepare the inputs.** Apply `log1p` to soften the effect of unusually large values, then standardize the three features so their original units do not dominate distance.
4. **Fit K-means.** Compare two to six groups using the silhouette score, which measures how well customers fit their assigned group relative to neighboring groups.
5. **Explain the groups.** Use median values in days, invoices, and pounds to describe the segments. Use PCA to draw a two-dimensional view of the three-feature clustering.

## Results

The notebook grouped **4,338 customers**. Two groups had the highest silhouette score (**0.433**) among the tested options.

| Segment | Customers | Median days since last purchase | Median invoices | Median recorded spend |
| --- | ---: | ---: | ---: | ---: |
| More recent, frequent buyers | 1,669 | 17 | 6 | £2,062.70 |
| Less recent, occasional buyers | 2,669 | 96 | 1 | £363.70 |

![PCA scatter plot of the customer segments](outputs/customer_segments.png)

These results describe customers with identifiable positive purchases at one retailer. The silhouette score measures separation in this dataset. The groups summarize historical behavior and can change if the observation window changes.

## Run on Windows

1. Open PowerShell in the folder that contains `retail_customer_segmentation.ipynb` and `requirements.txt`. With Python 3.11 installed, run:

   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   New-Item -ItemType Directory -Force data | Out-Null
   ```

2. Extract `Online Retail.xlsx` into the `data` folder. [Download the UCI dataset ZIP](https://archive.ics.uci.edu/static/public/352/online+retail.zip).
3. Launch Jupyter from the same PowerShell window:

   ```powershell
   .\.venv\Scripts\python.exe -m notebook
   ```

4. Open **retail_customer_segmentation.ipynb** and choose **Run → Run All Cells**. The notebook regenerates the chart and both CSV reports.

## Project files

| File | What's inside |
| --- | --- |
| [retail_customer_segmentation.ipynb](retail_customer_segmentation.ipynb) | Data preparation, clustering, interpretation, and experiments to try |
| [outputs/cluster_scores.csv](outputs/cluster_scores.csv) | Silhouette score for each cluster count |
| [outputs/segment_profiles.csv](outputs/segment_profiles.csv) | Customer count and median purchase behavior by segment |
| [outputs/customer_segments.png](outputs/customer_segments.png) | Two-dimensional PCA view |

## Dataset credit

Daqing Chen (2015), *Online Retail*, UCI Machine Learning Repository. Licensed under CC BY 4.0. [Dataset documentation and citation](https://doi.org/10.24432/C5BW33).
