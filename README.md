# Can synthetic hotel bookings tell us how long guests stay?

I wanted to test an AI-assisted analysis workflow without handing the analyst the original guest records. I used Python and Synthetic Data Vault (SDV) to generate 100 bookings from 2,000 fictional hotel records, then checked which questions the sample could answer.

**The synthetic sample put the median stay at 21 nights. The source median was 16 nights.** Both calculations use only records where checkout falls after check-in. The five-night difference shows why I would validate a synthetic estimate before using it for staffing or revenue planning.

**[Download the interactive dashboard](https://github.com/haniehfarshi/Hotel-Guest-Synthetic-Data-Analysis/raw/refs/heads/main/dashboard/index.html)** · [View HTML source](dashboard/index.html)

Open the downloaded file in your browser to filter the 100 synthetic bookings by room type and explore stay lengths and email domains. The data is embedded, so the dashboard works offline without Python.

## What changed in the sample?

| Measure | [Fictional source](hotel_guests_data.csv) | [Synthetic sample](hotel_guests_data_synthetic.csv) |
|---|---:|---:|
| Total records | 2,000 | 100 |
| Checkout after check-in | 1,013 | 43 |
| Checkout before check-in | 887 | 52 |
| Same-day checkout | 31 | 3 |
| Incomplete date pair | 69 | 2 |
| Median overnight stay | 16 nights | 21 nights |
| Most frequent overnight stay | 14 nights | 7 nights |
| Basic rooms, all records | 87.1% | 85% |

Room mix was similar, but the date problems were already present in the source. I calculated nights as checkout minus check-in and excluded missing, zero and negative durations from stay statistics. Taking the absolute value would turn reversed dates into apparently valid stays.

The sample also illustrates a limit of customer segmentation. The top email domains differ by just one record (38 versus 37), and both are example domains. To count repeat corporate or household customers, I would need a stable account ID, verified account type and a definition of repeat business.

## Original ChatGPT prompt

I attached [the synthetic CSV](hotel_guests_data_synthetic.csv) and used this prompt to generate the Python analysis and dashboard.

> Create a Jupyter notebook to explore this hotel guest data. Use pandas and Plotly (or any other package or library you prefer).
>
> 1. Firstly, I want to know how many nights our guests usually stay at our hotel.
> 2. Secondly, I'm curious what are the most common email domains of our guests.
> 3. Identify how many regular individual household customers and how many high-volume corporate office accounts we have in our data.
>
> Add code comments to walk the reader through, and mention all the gotchas and data warnings (such as missing values or invalid data). Finally, generate a live dashboard for me to look at the results.

## Explore the work

1. **[Generate synthetic data](Create_Synthetic_Data_for_AI_Analysis.ipynb)** — I loaded the source with CSVHandler, inspected inferred metadata, corrected billing address from an identifier to an address, validated the schema and fitted a Gaussian copula model.
2. **[Review the analysis and charts](Hotel_Guests.ipynb)** — I checked missing values and duplicates, parsed dates, separated overnight stays and examined email domains. The final cell uses the [HTML template](dashboard_template.html) to create a filterable dashboard from grouped counts.

## Run locally

Download the repository and open a terminal in its folder.

```bash
python -m pip install jupyterlab pandas==2.3.3 matplotlib==3.11.0 sdv==2.2.1
jupyter lab
```

Run **Hotel_Guests.ipynb** with the included sample to reproduce the analysis. Open `dashboard/index.html` locally after running the final cell.

To experiment with a fresh sample, run the generation notebook. It writes `_metadata.json` and `hotel_guests_data_regenerated.csv`. Change the analysis notebook's CSV path to use that file. Sampling can change the results, so review the written conclusions after rerunning. Graphviz is optional for the schema diagram.

Both datasets are fictional, including the contact and payment fields. This project demonstrates synthetic data generation and validation. It does not establish a privacy guarantee for real guest data.
