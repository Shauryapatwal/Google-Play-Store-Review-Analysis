# Google Play Store Review Analytics Dashboard
 
An interactive analytics dashboard built from Google Play Store app data and user reviews. A Jupyter notebook cleans the data with **pandas**, builds **Plotly** charts, and writes one HTML dashboard (`web page.html`). Ten fixed charts are always visible. Six task charts appear only during set time windows (IST), controlled by client-side JavaScript.
 
## Features
 
- **10 fixed charts:** categories, free vs paid, rating distribution, review sentiment, installs by category, updates over time, revenue, genres, update-vs-rating scatter, and paid vs free ratings.
- **6 time-gated task charts** (each is shown only in its IST window):
 
| Task | Chart | Window (IST) | Interaction |
|------|-------|--------------|-------------|
| 1 | Clustered heatmap with dendrogram (z-scores of 6 category metrics) | 3:00 PM to 5:00 PM | Z-score / Raw toggle |
| 2 | Sunburst: category, Free/Paid, rating band | 6:00 PM to 8:00 PM | Click to drill down |
| 3 | Radar: Free vs Paid on six percentile scores | 1:00 PM to 2:00 PM | Category dropdown |
| 4 | Calendar heatmap with 3-month moving-average forecast | 6:00 PM to 9:00 PM | Category dropdown |
| 5 | Hexagon density (size vs rating) with marginal histograms and IQR outliers | 5:00 PM to 7:00 PM | Hover, legend toggles |
| 6 | Streamgraph with anomaly detection (growth and rolling z-score) | 4:00 PM to 6:00 PM | Monthly / Cumulative / Growth buttons |
 
- Some labels are translated into other languages (for example Spanish, French, Japanese) as part of the task requirements.
- To test a task chart outside its window, add `?force=N` (N = 1 to 6) to the dashboard URL.
 
## Methods used
 
- Cleaning and filtering with pandas (groupby, boolean masks, regex, `pd.cut`, rolling windows)
- Bayesian weighted rating, percentile ranks, composite scores
- Z-scores and Ward hierarchical clustering (SciPy)
- IQR outlier detection
- Moving-average forecast
- Rolling z-score anomaly detection
- Hexagonal binning (matplotlib `hexbin`, drawn in Plotly)
- VADER sentiment analysis (NLTK)
 
## Project structure
 
```
.
├── internship_final.ipynb      # main notebook (run this)
├── Play Store Data Copy.xls    # app data (CSV format)
├── User Reviews Copy.xls       # review data (CSV format)
├── README.md
└── (generated) html files/     # individual chart pages and "web page.html"
```
 
## Getting started
 
### Requirements
 
- Python 3.10+
- pandas, numpy, scipy, matplotlib
- plotly
- scikit-learn
- nltk (with the `vader_lexicon` data)
- Jupyter
 
### Install
 
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install pandas numpy scipy matplotlib plotly scikit-learn nltk notebook
python -c "import nltk; nltk.download('vader_lexicon')"
```
 
### Run
 
1. Keep the two data files in the same folder as the notebook.
2. Open `internship_final.ipynb` in Jupyter and run all cells.
3. The notebook writes the chart pages and `web page.html`, then opens the dashboard in your browser.
 
## Key findings
 
- About 93% of listings are free; the average rating is 4.19.
- Review sentiment: about 64% positive, 22% negative, 14% neutral.
- Family has the largest share of estimated revenue.
- Task 1: Family leads the composite ranking, followed by Entertainment and Game.
- Task 3: Paid apps score higher overall (66.7 vs 52.1) on rating and engagement; Free apps win on reach.
- Task 6: nine growth anomalies, eight of them in June to August 2018.
 
## Limitations
 
- Task filters are strict, so some charts use small samples (for example, only 7 apps in Task 4 and 33 in Task 5). Results describe the filtered sets, not the whole store.
- Task 1 does not remove repeated app names, so its 53 rows are 49 distinct apps.
- Revenue is an estimate (price x install bucket). The Task 4 forecast is a simple moving average.
- Time windows hide charts in the browser only; the data is still in the page source.