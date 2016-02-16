#Output Files

The output of Simmobility_LT consists of 3 types of outputs. They are csv files, console output, and database dumps.

## csv files

This is an overview of all the csv files of Simmobility_LT

### bids.csv

The bids file is the biggest and most elaborate file output. It contains all the bids that households have done on units on simulation day <i>x</i>. The colums of this file are like this:

    bid_timestamp, seller_id, bidder_id, unit_id, bidder wtp, bidder wp+wp_error, wp_error, affordability, currentUnitHP,target_price, hedonicprice, lagCoefficient, asking_price, bid_value, bids_counter (daily), bid_status, logsum, floor_area, type_id, HHPC, UPC