 blinkit-delivery-sla-diagnostic : Where the 10mins promise breaks, why and the three fixes to make first
 Branch : main

 Overview:
 This decision pack diagnoses why Blinkit's 10mins delivery promise is slipping across Mumbai and Bengaluru dark-store cluster using a 4week synthetic order dataset(5th Oct to 1st Nov 2026). It cleans the raw extract reproducibly (part A), isolates statistically tested bottleneck patterns (part B), model delivery-time drivers and sizes three candidate fixes via OLS regression (part C), and wraps the verified outputs into a governed AI insight assistant, chart specification and executive memo (part D).

 Data Fingerprint:
 After running generate_data.py the raw extract (data/orders_raw.csv) matches these exact fingerprint lines (outputs/fingerprint.txt)
 
orders_raw.csv rows = 9060
sum of items = 37016
sum of store_id = 59229

