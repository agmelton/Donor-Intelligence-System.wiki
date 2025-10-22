### Dataset Summary
- **File:** `donors.csv`
- **Rows:** 1,650  
- **Columns:** donor_id, first_donation, last_donation, donation_count, total_donated  
- **Type:** Fully synthetic donor data created for demonstration purposes.  

### Analytical Pipeline
1. **Aggregation** – Calculate repeat donation rates and average donation size per quarter.  
2. **Segmentation** – Classify donors by giving frequency and amount (Monthly, Annual, Major, etc.).  
3. **Trend Analysis** – Measure donor retention rate and LTV over time.  
4. **Visualization** – Export high-resolution (300 dpi) visuals embedded in the dashboard and README.  

### Metrics
| Metric | Description | Visualization |
|--------|--------------|----------------|
| Retention Rate (%) | Repeat donors per quarter | `donor_retention_avgdonation.png` |
| Avg. Donation ($) | Mean gift value per quarter | Same chart |
| Segment Composition (%) | Distribution by donor type | `donor_segment_pie.png` |
| LTV Distribution | Histogram of total donations | `ltv_distribution.png` |
| Donation Frequency | Count of donors by # of donations | `donors_by_count.png` |