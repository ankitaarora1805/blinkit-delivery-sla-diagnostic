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
Question: How many minutes would each fix save over the next 4 weeks?
Chart type : Horizontal bar chart
Comparison : easier to show which fix is saves most number of minutes with respect to other fixes.
Axis and Units :
Y-axis we have 3 fixes (shorter_radius_0_5_km, evening_peak_capacity, fruits_veg_picking) and on X-axis we have the number of minutes saved by each fix.
Baseline is at 0mins, to see which fix has saved how many minutes , the baseline at zero gives the exact number, if the baseline is changed the number and the difference between each fix will be skewed.
Colour palette used is colourblind friendly, each fix has its own colour, shorter_radius_0_5km has blue, evening_peak_capacity has teal and fruits_veg_picking has orange colour.
Table used:
fix_key	| estimated_minutes_saved	| operational_priority
shorter_radius_0_5km	| 9028.5037	| Priority 3 (high cost / coverage loss)
evening_peak_capacity	| 7017.7456	| Priority 1 (recommended first)
fruits_veg_picking	| 2960.5123	| Priority 2 (recommended second)

Chart 3 : Mean regression residual by cluster
The data file used is outpur/part_c_residual_by_cluster
Question : Which cluster runs slower for the +0.5mins thershold that is set?
Chart type : diverging bar chart
comparison : showing diverging number which are below 0.0 baseling
Baseline: baseline is 0.0 give the exact length of the bar with respect to the numbers provided, and also to show the numbers that are less than 0.0
Axis and units :
Y-axis we have 6 cluster (Andheri, Koramangala, Whitefield, Powai, HSR layout, Thane) and on X-axis we have Mean residual in minutes with a reference line of +0.5mins 
Colour Palette used is colourblind friendly, The highest number is shown in pale orange colour and the rest of the numbers are shown in grey colour. The reference line is dotted and is in black colour.
Table used:
cluster	| residual
Andheri	| 0.9345
Koramangala	| 0.3145
Whitefield	| 0.1895
Powai	| -0.4657
HSR Layout	| -0.4916
Thane	| -0.4986

Dashboard:
All the charts are on a titled dashboard, Chart 1 sits on the top left corner, chart 2 on the right side of chart 1 and chart 3 on the bottom of the two charts, Chart 1 acts like a filter for all the 3 charts, for example: to find out how the cluster with highest on time delivery % is doing , we just select Andheri as it is highest cluster in chart 1 which will give the number of minutes the cluster took.
