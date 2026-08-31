# Marketing Campaign A/B Test — Conversion Rate Analysis

**Business Question:** Does showing users an ad campaign lead to higher conversion rates compared to showing a plain PSA (public service announcement)?

**Approach:** Users were split into two groups — "ad" (received the marketing campaign) and "psa" (control group). I compared the conversion rate between groups and ran an independent t-test to check if the difference was statistically significant.

**Results:**
- Ad group conversion rate: 2.55%
- PSA group conversion rate: 1.79%
- P-value: 1.7 × 10⁻¹³ (far below 0.05)

**Recommendation:** The ad campaign group converted at a meaningfully higher rate than the control group, and this difference is highly unlikely to be due to random chance. I'd recommend continuing/scaling the ad campaign, as it's driving a real lift in conversions.

**Limitation noted:** Group sizes were unbalanced (564,577 in "ad" vs 23,524 in "psa"), which is common in real-world tests but worth flagging — a more balanced split in future tests would strengthen confidence further.

<img width="752" height="567" alt="conversion" src="https://github.com/user-attachments/assets/a2f6aacd-419f-42d1-8882-305bcb96f68f" />

**Tools used:** Python (pandas, scipy, matplotlib)
