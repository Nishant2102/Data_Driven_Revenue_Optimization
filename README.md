# Marketing campaign analysis

Which marketing activities were associated with higher collections, and did the pattern change with hospital size?

I used [the campaign data](Campaign-Data.csv) to compare phone calls, emails, flyers and sales visits across small, medium and large hospitals. The [notebook](Marketing_Strategy.ipynb) goes through the data checks, correlations and regression models.

## What stood out

Direct contact with the sales team had a strong association with collections. One thing I'd check before recommending more visits is when they happened. If salespeople visited hospitals that were already close to paying, the model could give those visits too much credit.

![Estimated returns by campaign](ROI-Summary.png)

[Summary table](consolidated_summary.csv) · [Business context](business-scenario.jpg) · [Campaign comparison](bettertactics.jpg)

## Run the notebook

From the repo root, use a Python virtual environment and run the cells in order.

```bash
pip install -r requirements.txt
jupyter lab Marketing_Strategy.ipynb
```
