Chart 1 : On time delivery % by cluster
The data file used is output/part_b_cluster_table
Question : Which dark store cluster has the lowest time percentage when compared to the other clusters? (<=10mins).
Chart Type : horizontal bar chart
Comparison : Easier to compare with other clusters , to show which one is the highest and which one is the lowest.
Axis and units :
Y-aixs we have 6 clusters (Andheri, HSR Layout, Koramangala, Powai, Thane, Whitefield) and on X-axis we have on_time_pct %.
Baseline is at 0% which keeps the bar length directly proportional to the length of the percentage available (lie factor = 1.0), removing the baseline from 0% to anyother number will give skew the percentages shown.
Colour palette used, is colourblind friendly, which is orange-blue diverging palette, which means, the highest percentage gets blue colour and the lowest percentage gets orange colour.
Table used :
cluster	orders | on_time_pct	| mean_delivery_min
Andheri	| 1463	| 64.9351	| 9.6446
Koramangala	| 1482	| 71.8623 |	9.0607
Whitefield	| 1447	| 76.5722	| 8.8487
Powai	| 1437	| 84.2032	| 8.3104
HSR Layout	| 1456	| 85.0275	| 8.2754
Thane	| 1449	| 85.0932 |	8.2602

Chart 2 : Minutes saved by Fixes over 4weeks
The data file used is output_part_c_results.txt, Data has been copied to create a dummy file that can be used to create 
