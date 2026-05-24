# Customer Segmentation Profiles

## Overview
Using K-Means clustering (K=4), we have segmented the customer base into four distinct profiles based on their financial and behavioral data.

### Statistical Summary
           Age  Annual_Income_USD  Monthly_Platform_Spend  Platform_Tenure_Months  Recent_Support_Tickets  Avg_Delivery_Delay_Days  Churn_Target
Cluster                                                                                                                                         
0        57.91           64393.85                  119.04                   95.87                    0.49                     1.20          0.17
1        24.33           71625.52                  922.11                    6.09                    2.97                     2.51          0.39
2        33.83           32148.59                   86.37                   10.33                    5.99                     5.57          0.62
3        41.63          110354.25                  651.46                   53.86                    0.99                     0.80          0.10

## The 4 Personas
*(Note: Match the Cluster Numbers from the table above to the descriptions below based on their averages)*

**The Premium Loyalists**
* **Characteristics:** Highest income, highest monthly spend, longest tenure.
* **Behavior:** They rarely submit support tickets and experience very few delivery delays.
* **Risk Level:** Very Low Churn Risk.

**The Budget/At-Risk Users**
* **Characteristics:** Low income, low spend, very short tenure.
* **Behavior:** Highly dissatisfied. They submit the most support tickets and experience the highest delivery delays.
* **Risk Level:** Extremely High Churn Risk.

**The Young Trend-Chasers**
* **Characteristics:** Youngest demographic, mid-to-high income, very high monthly spend.
* **Behavior:** They spend a lot but have very short tenures on the platform. 
* **Risk Level:** Moderate/High Churn Risk (Flight risks if trends change).

**The Passive Veterans**
* **Characteristics:** Oldest demographic, average income, lowest monthly spend.
* **Behavior:** Incredible loyalty (longest tenure) with almost zero support tickets. They are perfectly content with basic services.
* **Risk Level:** Low Churn Risk.
