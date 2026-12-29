# FUTURE_DS_03
Marketing funnel and conversion analysis using Python: where prospects drop off and which channels convert best. Data Science & Analytics internship task at Future Interns.
# Marketing Funnel and Conversion Analysis

Task 3 of my Data Science & Analytics internship at Future Interns. I analyzed marketing lead data to see how many leads become deals, which channels convert best and how long closing takes.

## Dataset
[Marketing Funnel by Olist on Kaggle](https://www.kaggle.com/olistbr/marketing-funnel-olist): 8,000 marketing qualified leads and 842 closed deals, joined on `mql_id`. 60 missing lead sources were grouped as `unknown`.

## Tools
Python, pandas, Matplotlib, Jupyter Notebook

## Findings

**Overall conversion rate: 10.5%** (842 of 8,000 leads)

### Channels
Paid search (12.3%) and organic search (11.8%) are the strongest identified channels. Social converts 5.6% and email 3.0%. Leads with an unknown source convert at 16.7%, which points to a tracking gap.

![Conversion by channel](conversion_by_channel.png)

### Time to close
The median time to close is 14 days and 65.8% of deals close within 30 days. About 17.8% take more than 90 days.

![Time to close](time_to_close.png)

### Business segments
Home decor and health and beauty bring the most won deals. This covers won deals only, so it does not compare conversion between segments.

![Top business segments](top_segments.png)

## Recommendations
1. Prioritise paid and organic search, after checking cost per deal.
2. Review targeting for social and email campaigns.
3. Improve lead source tracking.
4. Follow up actively in the first 30 days and nurture older leads.

## Files
- `funnel_analysis.ipynb`: full analysis with code and insights

## Author
Ajay Lodha
