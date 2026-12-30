Restoring Blinkit's 10-minute delivery promise
To: Regional Operations Director, Mumbai and Bengaluru
From : Operations Anayst
Date : 30th December 2026

Problem :
The share of orders delivered within 10mins is slipping and a single city-side average hides where the promise breaks. Across 8734 clean orders over 4weeks, performance collapses in three clusters, Andheri | Evening (8.26275), Koramangala | Evening (30.5785%) and Whitefield | Lunch (51.49865), Powai and Thane remain healthy.

Challenge:
Raw extracts arrived with duplicates, blank delivery time, typing error, inconsistent spellings, required cleaning rules before diagnosis. Statiscally , two cautions govern action: the three bottlenecks cells were selected after looking at the data so test 1'sp-value (0.0000) overstates the evidence and riders_per_open_order correlates -0.9607 with evening_peak, distorting its regression coefficient +0.2662. Finally, regression shows correlation, no causation and Andheri still runs +0.9345mins slower than the model predcits (cause unknown)

Resolution:
Fund three fixes in operational priority order(rather than raw minutes saved alone):
evening_peak_capacity(7017.7456 mins saved), deploy first to relieve Andheri | evening and Koramangala | evening with out losing coverage.
fruits_veg_picking(2960.5123 mins saved): Streamline dark store picking for the slowest category(62.8239%)
shorter_radius_0_5_km(9028.5037mins saved) defer last because shrinking zones risks INR revenue loss and high store-opening costs.

Caveat: Historical correlations do no guarantee full savings, Andheri's un-modeled delay(cause unknown) may limit peak-rider gains.
Next step: city fleet lead to launch a randomised store-evening A/Btest of evening_peak_capacity with alpha=0.05 in Andheri and Koramangala by 11th Jan 2027.
