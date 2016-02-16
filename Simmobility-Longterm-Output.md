#Output Files

The output of Simmobility_LT consists of 3 types of outputs. They are csv files, console output, and database dumps.

## csv files

This is an overview of all the csv files of Simmobility_LT

#### bids.csv

The bids file is the biggest and most elaborate file output. It contains all the bids that households have done on units on simulation day <i>x</i>. The colums of this file are like this:

    bid_timestamp, seller_id, bidder_id, unit_id, bidder wtp, bidder wp+wp_error, wp_error, affordability, currentUnitHP,target_price, hedonicprice, lagCoefficient, asking_price, bid_value, bids_counter (daily), bid_status, logsum, floor_area, type_id, HHPC, UPC


####screeningProbabilities.csv

This file will contain the cummulative probability that a household would want to move to a certain <i>alternative</i>. An <i>alternative</i> is a set of planning zone and housing type combination.

####errors.csv

This file will contain all the error messages that were generated during the simulation


## console output

The Simmobility_LT console output is generally used to monitor the simulation and looks as such:


[Tue Feb 16 11:03:37 2016][main_impl.cpp:489] Simulation #:  1
	[Tue Feb 16 11:03:37 2016][main_impl.cpp:219] Starting SimMobility, version 0.1
	[Tue Feb 16 11:03:40 2016][DataManager.cpp:70] Loaded 171654 buildings.
	[Tue Feb 16 11:03:41 2016][DataManager.cpp:72] Loaded 116468 postcodes.
	[Tue Feb 16 11:03:42 2016][DataManager.cpp:74] Loaded 116468 amenities.
	[Tue Feb 16 11:03:43 2016][DataManager.cpp:95] amenitiesById pairs 113363
	TAZs loaded
	AM costs loaded
	PM costs loaded
	OP costs loaded
	[Tue Feb 16 11:06:07 2016][HM_Model.cpp:1247] Initial Individuals: 4040920
	[Tue Feb 16 11:06:31 2016][HM_Model.cpp:1251] Number of households: 1149325. Households used: 1149325
	[Tue Feb 16 11:06:56 2016][HM_Model.cpp:1255] Number of units: 1354103. Units Used: 1354103
	[Tue Feb 16 11:07:05 2016][HM_Model.cpp:1258] Awakening probability: 982563
	[Tue Feb 16 11:07:05 2016][HM_Model.cpp:1261] Number of postcodes: 116468
	[Tue Feb 16 11:07:05 2016][HM_Model.cpp:1264] Vehicle Ownership coefficients: 41
	[Tue Feb 16 11:07:05 2016][HM_Model.cpp:1267] Taxi access coefficients: 22
	[Tue Feb 16 11:07:07 2016][HM_Model.cpp:1270] Number of establishments: 161761
	[Tue Feb 16 11:07:24 2016][HM_Model.cpp:1273] Number of jobs: 4042889
	[Tue Feb 16 11:07:24 2016][HM_Model.cpp:1276] Number of interest rate quarters: 8
	[Tue Feb 16 11:07:31 2016][HM_Model.cpp:1279] Number of vehicle ownership logsums: 1141881
	[Tue Feb 16 11:07:34 2016][HM_Model.cpp:1282] Number of mrt distances: 1048575
	[Tue Feb 16 11:07:34 2016][HM_Model.cpp:1285] Number of taz: 1267
	[Tue Feb 16 11:07:37 2016][HM_Model.cpp:1288] Number of houseHoldHits: 1149325
	[Tue Feb 16 11:07:37 2016][HM_Model.cpp:1291] Number of tazLogsumWeights: 0
	[Tue Feb 16 11:07:37 2016][HM_Model.cpp:1294] Number of LogsumMtzV2: 1092
	[Tue Feb 16 11:07:37 2016][HM_Model.cpp:1297] Number of planning areas: 57
	[Tue Feb 16 11:07:37 2016][HM_Model.cpp:1300] Number of planing subzones: 311
	[Tue Feb 16 11:07:37 2016][HM_Model.cpp:1303] Number of Mtz: 515
	[Tue Feb 16 11:07:37 2016][HM_Model.cpp:1306] Number of mtz taz lookups: 1265
	[Tue Feb 16 11:07:37 2016][HM_Model.cpp:1309] Number of alternative region names: 216
	[Tue Feb 16 11:07:37 2016][HM_Model.cpp:1316] Number of zonal landuse variable values: 216
	[Tue Feb 16 11:07:56 2016][HM_Model.cpp:1319] Number of PopulationPerPlanningArea rows: 32488
	[Tue Feb 16 11:07:56 2016][HM_Model.cpp:1322] Number of Hits Individual Logsum rows: 35714
	[Tue Feb 16 11:08:01 2016][HM_Model.cpp:1326] Number of Hits Individual VehicleOwnership Logsum rows: 1149325
	[Tue Feb 16 11:08:01 2016][HM_Model.cpp:1329] Number of Screening Cost Time rows: 1761
	[Tue Feb 16 11:08:01 2016][HM_Model.cpp:1332] Number of Accessibility fixed pz id rows: 42
	[Tue Feb 16 11:08:01 2016][HM_Model.cpp:1335] Number of Tenure Transition rate rows: 16
	[Tue Feb 16 11:08:01 2016][HM_Model.cpp:1338] Number of Owner Tenant Moving Rate rows: 11
	[Tue Feb 16 11:08:01 2016][HM_Model.cpp:1948] [Prefilter] Total number of HDB: 1017912
	[Tue Feb 16 11:08:01 2016][HM_Model.cpp:1949] [Prefilter] Total number of Condos: 328654
	[Tue Feb 16 11:08:01 2016][HM_Model.cpp:1950] Total units 1354103
	[Tue Feb 16 11:08:24 2016][HM_Model.cpp:1975] [Postfilter] Total number of HDB: 967017
	[Tue Feb 16 11:08:24 2016][HM_Model.cpp:1976] [Postfilter] Total number of Condos: 295789
	[Tue Feb 16 11:08:24 2016][HM_Model.cpp:1977] Total units 1270343
	[Tue Feb 16 11:08:29 2016][HM_Model.cpp:1444] total Population: 4040920
	[Tue Feb 16 11:08:29 2016][HM_Model.cpp:1446] There are 0 homeless households
	[Tue Feb 16 11:08:45 2016][HM_Model.cpp:1571] Initial Vacant units: 189429 onMarket: 71019 offMarket: 118410
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1598] The synthetic population contains 2294163 adult Singaporeans.
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1599] Minors. Male: 445471 Female: 400804
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1600] Young adults. Male: 836441 Female: 1019625
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1601] Middle-age adults. Male: 489686 Female: 537298
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1602] Elderly adults. Male: 137351 Female: 174244
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1603] Household type Enumeration
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1604] Couple and child 166141
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1605] Siblings and parents 118126
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1606] Single parent 8989
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1607] Engaged couple 63575
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1608] Orphaned siblings 91643
	[Tue Feb 16 11:09:17 2016][HM_Model.cpp:1609] Multigenerational 521978
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:108] Parcels with HDB loaded 9601
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:110] TAO by quarters loaded 78
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:112] unit price sums loaded 0
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:114] land values loaded 1170
	minLotSize100
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:172] Time Interval 30
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:173] Initial Developers 0
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:174] Initial Templates 67
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:175] Initial Parcels 184323
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:176] Initial DevelopmentTypeTemplates 67
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:177] Initial TemplateUnitTypes 211
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:178] Parcel Amenities 9601
	[Tue Feb 16 11:09:42 2016][DeveloperModel.cpp:185] Initial Developer,Agents0
	[Tue Feb 16 11:09:43 2016][main_impl.cpp:366] Started all workgroups.
	[Tue Feb 16 11:09:43 2016][main_impl.cpp:367] Day of Simulation: 
	[Tue Feb 16 11:09:43 2016][main_impl.cpp:384]  Lifestyle1: 14 Lifestyle2: 0 Lifestyle3: 0
	[Tue Feb 16 11:12:34 2016][main_impl.cpp:430] Day 0 Housing market. Units: 80833 Bidders: 9602  Bids: 0 Accepted: 0 Exits: 0 Awakenings: 9608 
	[Tue Feb 16 11:17:56 2016][main_impl.cpp:430] Day 1 Housing market. Units: 81338 Bidders: 9585  Bids: 9017 Accepted: 3643 Exits: 317 Awakenings: 300 
	[Tue Feb 16 11:18:16 2016][main_impl.cpp:430] Day 2 Housing market. Units: 77271 Bidders: 9489  Bids: 379 Accepted: 296 Exits: 341 Awakenings: 300 
	[Tue Feb 16 11:21:30 2016][main_impl.cpp:430] Day 3 Housing market. Units: 76900 Bidders: 6090  Bids: 5072 Accepted: 2608 Exits: 200 Awakenings: 300 
	[Tue Feb 16 11:21:57 2016][main_impl.cpp:430] Day 4 Housing market. Units: 73909 Bidders: 6076  Bids: 560 Accepted: 426 Exits: 200 Awakenings: 300 
	[Tue Feb 16 11:23:31 2016][main_impl.cpp:430] Day 5 Housing market. Units: 73451 Bidders: 3693  Bids: 2413 Accepted: 1549 Exits: 94 Awakenings: 299 
	[Tue Feb 16 11:23:58 2016][main_impl.cpp:430] Day 6 Housing market. Units: 71656 Bidders: 3669  Bids: 599 Accepted: 427 Exits: 102 Awakenings: 300 
	[Tue Feb 16 11:24:44 2016][main_impl.cpp:430] Day 7 Housing market. Units: 71099 Bidders: 2410  Bids: 1008 Accepted: 767 Exits: 60 Awakenings: 300 
	[Tue Feb 16 11:25:17 2016][main_impl.cpp:430] Day 8 Housing market. Units: 70376 Bidders: 2337  Bids: 539 Accepted: 409 Exits: 58 Awakenings: 300 
	[Tue Feb 16 11:25:41 2016][main_impl.cpp:430] Day 9 Housing market. Units: 70115 Bidders: 1877  Bids: 494 Accepted: 405 Exits: 30 Awakenings: 300 
	[Tue Feb 16 11:26:04 2016][main_impl.cpp:430] Day 10 Housing market. Units: 69751 Bidders: 1790  Bids: 440 Accepted: 368 Exits: 35 Awakenings: 300 
	[Tue Feb 16 11:26:28 2016][main_impl.cpp:430] Day 11 Housing market. Units: 69538 Bidders: 1685  Bids: 380 Accepted: 320 Exits: 22 Awakenings: 298 
	[Tue Feb 16 11:26:46 2016][main_impl.cpp:430] Day 12 Housing market. Units: 69363 Bidders: 1620  Bids: 367 Accepted: 312 Exits: 24 Awakenings: 298 
	[Tue Feb 16 11:27:04 2016][main_impl.cpp:430] Day 13 Housing market. Units: 69145 Bidders: 1596  Bids: 346 Accepted: 288 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:27:23 2016][main_impl.cpp:430] Day 14 Housing market. Units: 69058 Bidders: 1568  Bids: 342 Accepted: 302 Exits: 29 Awakenings: 300 
	[Tue Feb 16 11:27:46 2016][main_impl.cpp:430] Day 15 Housing market. Units: 68892 Bidders: 1568  Bids: 341 Accepted: 295 Exits: 26 Awakenings: 300 
	[Tue Feb 16 11:28:02 2016][main_impl.cpp:430] Day 16 Housing market. Units: 68666 Bidders: 1570  Bids: 339 Accepted: 279 Exits: 30 Awakenings: 300 
	[Tue Feb 16 11:28:22 2016][main_impl.cpp:430] Day 17 Housing market. Units: 68519 Bidders: 1580  Bids: 333 Accepted: 276 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:28:40 2016][main_impl.cpp:430] Day 18 Housing market. Units: 68367 Bidders: 1585  Bids: 349 Accepted: 315 Exits: 26 Awakenings: 299 
	[Tue Feb 16 11:29:00 2016][main_impl.cpp:430] Day 19 Housing market. Units: 68225 Bidders: 1591  Bids: 341 Accepted: 287 Exits: 24 Awakenings: 300 
	[Tue Feb 16 11:29:13 2016][main_impl.cpp:430] Day 20 Housing market. Units: 68083 Bidders: 1591  Bids: 331 Accepted: 283 Exits: 19 Awakenings: 300 
	[Tue Feb 16 11:29:32 2016][main_impl.cpp:430] Day 21 Housing market. Units: 67912 Bidders: 1589  Bids: 338 Accepted: 286 Exits: 24 Awakenings: 300 
	[Tue Feb 16 11:29:47 2016][main_impl.cpp:430] Day 22 Housing market. Units: 67708 Bidders: 1607  Bids: 342 Accepted: 285 Exits: 21 Awakenings: 299 
	[Tue Feb 16 11:30:06 2016][main_impl.cpp:430] Day 23 Housing market. Units: 67597 Bidders: 1619  Bids: 334 Accepted: 275 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:30:24 2016][main_impl.cpp:430] Day 24 Housing market. Units: 67471 Bidders: 1631  Bids: 352 Accepted: 291 Exits: 25 Awakenings: 299 
	[Tue Feb 16 11:30:40 2016][main_impl.cpp:430] Day 25 Housing market. Units: 67312 Bidders: 1638  Bids: 326 Accepted: 268 Exits: 29 Awakenings: 300 
	[Tue Feb 16 11:31:01 2016][main_impl.cpp:430] Day 26 Housing market. Units: 67194 Bidders: 1647  Bids: 346 Accepted: 285 Exits: 18 Awakenings: 300 
	[Tue Feb 16 11:31:20 2016][main_impl.cpp:430] Day 27 Housing market. Units: 67125 Bidders: 1660  Bids: 353 Accepted: 282 Exits: 29 Awakenings: 300 
	[Tue Feb 16 11:31:33 2016][main_impl.cpp:430] Day 28 Housing market. Units: 66968 Bidders: 1658  Bids: 343 Accepted: 311 Exits: 27 Awakenings: 300 
	[Tue Feb 16 11:31:55 2016][main_impl.cpp:430] Day 29 Housing market. Units: 66808 Bidders: 1667  Bids: 354 Accepted: 290 Exits: 25 Awakenings: 300 
	[Tue Feb 16 11:32:11 2016][main_impl.cpp:430] Day 30 Housing market. Units: 66654 Bidders: 1659  Bids: 339 Accepted: 278 Exits: 22 Awakenings: 300 
	[Tue Feb 16 11:32:27 2016][main_impl.cpp:430] Day 31 Housing market. Units: 66534 Bidders: 1664  Bids: 336 Accepted: 273 Exits: 21 Awakenings: 299 
	[Tue Feb 16 11:32:47 2016][main_impl.cpp:430] Day 32 Housing market. Units: 66420 Bidders: 1702  Bids: 340 Accepted: 290 Exits: 12 Awakenings: 300 
	[Tue Feb 16 11:33:02 2016][main_impl.cpp:430] Day 33 Housing market. Units: 66272 Bidders: 1731  Bids: 359 Accepted: 301 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:33:23 2016][main_impl.cpp:430] Day 34 Housing market. Units: 66129 Bidders: 1730  Bids: 333 Accepted: 279 Exits: 19 Awakenings: 300 
	[Tue Feb 16 11:33:40 2016][main_impl.cpp:430] Day 35 Housing market. Units: 66019 Bidders: 1730  Bids: 350 Accepted: 295 Exits: 16 Awakenings: 300 
	[Tue Feb 16 11:33:56 2016][main_impl.cpp:430] Day 36 Housing market. Units: 65867 Bidders: 1744  Bids: 349 Accepted: 277 Exits: 23 Awakenings: 300 
	[Tue Feb 16 11:34:11 2016][main_impl.cpp:430] Day 37 Housing market. Units: 65740 Bidders: 1739  Bids: 334 Accepted: 278 Exits: 22 Awakenings: 300 
	[Tue Feb 16 11:34:27 2016][main_impl.cpp:430] Day 38 Housing market. Units: 65596 Bidders: 1753  Bids: 340 Accepted: 288 Exits: 26 Awakenings: 299 
	[Tue Feb 16 11:34:46 2016][main_impl.cpp:430] Day 39 Housing market. Units: 65470 Bidders: 1787  Bids: 347 Accepted: 292 Exits: 14 Awakenings: 298 
	[Tue Feb 16 11:35:00 2016][main_impl.cpp:430] Day 40 Housing market. Units: 65343 Bidders: 1805  Bids: 335 Accepted: 275 Exits: 13 Awakenings: 300 
	[Tue Feb 16 11:35:18 2016][main_impl.cpp:430] Day 41 Housing market. Units: 65289 Bidders: 1825  Bids: 341 Accepted: 282 Exits: 21 Awakenings: 300 
	[Tue Feb 16 11:35:37 2016][main_impl.cpp:430] Day 42 Housing market. Units: 65213 Bidders: 1858  Bids: 347 Accepted: 273 Exits: 17 Awakenings: 299 
	[Tue Feb 16 11:35:53 2016][main_impl.cpp:430] Day 43 Housing market. Units: 65134 Bidders: 1860  Bids: 356 Accepted: 278 Exits: 21 Awakenings: 300 
	[Tue Feb 16 11:36:11 2016][main_impl.cpp:430] Day 44 Housing market. Units: 64992 Bidders: 1872  Bids: 361 Accepted: 284 Exits: 19 Awakenings: 300 
	[Tue Feb 16 11:36:26 2016][main_impl.cpp:430] Day 45 Housing market. Units: 64827 Bidders: 1899  Bids: 356 Accepted: 291 Exits: 17 Awakenings: 300 
	[Tue Feb 16 11:36:44 2016][main_impl.cpp:430] Day 46 Housing market. Units: 64675 Bidders: 1919  Bids: 369 Accepted: 300 Exits: 17 Awakenings: 299 
	[Tue Feb 16 11:36:59 2016][main_impl.cpp:430] Day 47 Housing market. Units: 64537 Bidders: 1930  Bids: 342 Accepted: 263 Exits: 18 Awakenings: 300 
	[Tue Feb 16 11:37:14 2016][main_impl.cpp:430] Day 48 Housing market. Units: 64423 Bidders: 1959  Bids: 345 Accepted: 284 Exits: 15 Awakenings: 300 
	[Tue Feb 16 11:37:30 2016][main_impl.cpp:430] Day 49 Housing market. Units: 64293 Bidders: 1962  Bids: 347 Accepted: 284 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:37:45 2016][main_impl.cpp:430] Day 50 Housing market. Units: 64188 Bidders: 1996  Bids: 349 Accepted: 295 Exits: 12 Awakenings: 299 
	[Tue Feb 16 11:38:03 2016][main_impl.cpp:430] Day 51 Housing market. Units: 64072 Bidders: 2005  Bids: 356 Accepted: 271 Exits: 11 Awakenings: 300 
	[Tue Feb 16 11:38:16 2016][main_impl.cpp:430] Day 52 Housing market. Units: 64001 Bidders: 2024  Bids: 350 Accepted: 290 Exits: 19 Awakenings: 300 
	[Tue Feb 16 11:38:33 2016][main_impl.cpp:430] Day 53 Housing market. Units: 63949 Bidders: 2069  Bids: 344 Accepted: 262 Exits: 15 Awakenings: 300 
	[Tue Feb 16 11:38:53 2016][main_impl.cpp:430] Day 54 Housing market. Units: 63782 Bidders: 2072  Bids: 379 Accepted: 303 Exits: 16 Awakenings: 299 
	[Tue Feb 16 11:39:10 2016][main_impl.cpp:430] Day 55 Housing market. Units: 63657 Bidders: 2083  Bids: 356 Accepted: 299 Exits: 16 Awakenings: 299 
	[Tue Feb 16 11:39:26 2016][main_impl.cpp:430] Day 56 Housing market. Units: 63540 Bidders: 2102  Bids: 340 Accepted: 260 Exits: 23 Awakenings: 300 
	[Tue Feb 16 11:39:45 2016][main_impl.cpp:430] Day 57 Housing market. Units: 63487 Bidders: 2110  Bids: 353 Accepted: 300 Exits: 14 Awakenings: 300 
	[Tue Feb 16 11:40:04 2016][main_impl.cpp:430] Day 58 Housing market. Units: 63392 Bidders: 2137  Bids: 366 Accepted: 296 Exits: 14 Awakenings: 300 
	[Tue Feb 16 11:40:19 2016][main_impl.cpp:430] Day 59 Housing market. Units: 63279 Bidders: 2146  Bids: 361 Accepted: 279 Exits: 17 Awakenings: 299 
	[Tue Feb 16 11:40:37 2016][main_impl.cpp:430] Day 60 Housing market. Units: 63202 Bidders: 2143  Bids: 351 Accepted: 295 Exits: 18 Awakenings: 300 
	[Tue Feb 16 11:40:52 2016][main_impl.cpp:430] Day 61 Housing market. Units: 63148 Bidders: 2165  Bids: 344 Accepted: 265 Exits: 25 Awakenings: 299 
	[Tue Feb 16 11:41:10 2016][main_impl.cpp:430] Day 62 Housing market. Units: 63044 Bidders: 2192  Bids: 353 Accepted: 278 Exits: 22 Awakenings: 300 
	[Tue Feb 16 11:41:28 2016][main_impl.cpp:430] Day 63 Housing market. Units: 62974 Bidders: 2215  Bids: 353 Accepted: 290 Exits: 12 Awakenings: 299 
	[Tue Feb 16 11:41:46 2016][main_impl.cpp:430] Day 64 Housing market. Units: 62892 Bidders: 2216  Bids: 365 Accepted: 285 Exits: 31 Awakenings: 300 
	[Tue Feb 16 11:42:04 2016][main_impl.cpp:430] Day 65 Housing market. Units: 62787 Bidders: 2233  Bids: 358 Accepted: 263 Exits: 15 Awakenings: 300 
	[Tue Feb 16 11:42:21 2016][main_impl.cpp:430] Day 66 Housing market. Units: 62692 Bidders: 2259  Bids: 359 Accepted: 281 Exits: 13 Awakenings: 299 
	[Tue Feb 16 11:42:35 2016][main_impl.cpp:430] Day 67 Housing market. Units: 62625 Bidders: 2281  Bids: 353 Accepted: 270 Exits: 15 Awakenings: 300 
	[Tue Feb 16 11:42:54 2016][main_impl.cpp:430] Day 68 Housing market. Units: 62538 Bidders: 2286  Bids: 374 Accepted: 295 Exits: 21 Awakenings: 300 
	[Tue Feb 16 11:43:09 2016][main_impl.cpp:430] Day 69 Housing market. Units: 62432 Bidders: 2311  Bids: 361 Accepted: 272 Exits: 14 Awakenings: 300 
	[Tue Feb 16 11:43:28 2016][main_impl.cpp:430] Day 70 Housing market. Units: 62430 Bidders: 2337  Bids: 367 Accepted: 290 Exits: 15 Awakenings: 300 
	[Tue Feb 16 11:43:46 2016][main_impl.cpp:430] Day 71 Housing market. Units: 62372 Bidders: 2350  Bids: 368 Accepted: 278 Exits: 22 Awakenings: 300 
	[Tue Feb 16 11:44:04 2016][main_impl.cpp:430] Day 72 Housing market. Units: 62312 Bidders: 2344  Bids: 371 Accepted: 302 Exits: 25 Awakenings: 300 
	[Tue Feb 16 11:44:24 2016][main_impl.cpp:430] Day 73 Housing market. Units: 62220 Bidders: 2354  Bids: 347 Accepted: 269 Exits: 23 Awakenings: 298 
	[Tue Feb 16 11:44:43 2016][main_impl.cpp:430] Day 74 Housing market. Units: 62174 Bidders: 2355  Bids: 363 Accepted: 271 Exits: 21 Awakenings: 299 
	[Tue Feb 16 11:44:59 2016][main_impl.cpp:430] Day 75 Housing market. Units: 62150 Bidders: 2376  Bids: 356 Accepted: 281 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:45:16 2016][main_impl.cpp:430] Day 76 Housing market. Units: 62009 Bidders: 2389  Bids: 355 Accepted: 262 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:45:31 2016][main_impl.cpp:430] Day 77 Housing market. Units: 61942 Bidders: 2426  Bids: 361 Accepted: 269 Exits: 23 Awakenings: 300 
	[Tue Feb 16 11:45:49 2016][main_impl.cpp:430] Day 78 Housing market. Units: 61894 Bidders: 2468  Bids: 369 Accepted: 312 Exits: 11 Awakenings: 300 
	[Tue Feb 16 11:46:06 2016][main_impl.cpp:430] Day 79 Housing market. Units: 61841 Bidders: 2497  Bids: 367 Accepted: 256 Exits: 15 Awakenings: 300 
	[Tue Feb 16 11:46:25 2016][main_impl.cpp:430] Day 80 Housing market. Units: 61711 Bidders: 2503  Bids: 360 Accepted: 294 Exits: 25 Awakenings: 299 
	[Tue Feb 16 11:46:43 2016][main_impl.cpp:430] Day 81 Housing market. Units: 61667 Bidders: 2511  Bids: 363 Accepted: 267 Exits: 19 Awakenings: 299 
	[Tue Feb 16 11:47:03 2016][main_impl.cpp:430] Day 82 Housing market. Units: 61648 Bidders: 2523  Bids: 365 Accepted: 274 Exits: 23 Awakenings: 299 
	[Tue Feb 16 11:47:21 2016][main_impl.cpp:430] Day 83 Housing market. Units: 61571 Bidders: 2547  Bids: 370 Accepted: 277 Exits: 23 Awakenings: 300 
	[Tue Feb 16 11:47:37 2016][main_impl.cpp:430] Day 84 Housing market. Units: 61516 Bidders: 2585  Bids: 376 Accepted: 263 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:47:56 2016][main_impl.cpp:430] Day 85 Housing market. Units: 61494 Bidders: 2599  Bids: 363 Accepted: 301 Exits: 27 Awakenings: 300 
	[Tue Feb 16 11:48:13 2016][main_impl.cpp:430] Day 86 Housing market. Units: 61459 Bidders: 2615  Bids: 378 Accepted: 263 Exits: 25 Awakenings: 300 
	[Tue Feb 16 11:48:33 2016][main_impl.cpp:430] Day 87 Housing market. Units: 61429 Bidders: 2648  Bids: 369 Accepted: 305 Exits: 26 Awakenings: 300 
	[Tue Feb 16 11:48:53 2016][main_impl.cpp:430] Day 88 Housing market. Units: 61339 Bidders: 2642  Bids: 376 Accepted: 282 Exits: 22 Awakenings: 300 
	[Tue Feb 16 11:49:07 2016][main_impl.cpp:430] Day 89 Housing market. Units: 61264 Bidders: 2672  Bids: 372 Accepted: 291 Exits: 13 Awakenings: 300 
	[Tue Feb 16 11:49:25 2016][main_impl.cpp:430] Day 90 Housing market. Units: 61197 Bidders: 2666  Bids: 359 Accepted: 263 Exits: 26 Awakenings: 300 
	[Tue Feb 16 11:49:42 2016][main_impl.cpp:430] Day 91 Housing market. Units: 53162 Bidders: 2684  Bids: 363 Accepted: 273 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:50:00 2016][main_impl.cpp:430] Day 92 Housing market. Units: 53321 Bidders: 2719  Bids: 362 Accepted: 283 Exits: 18 Awakenings: 300 
	[Tue Feb 16 11:50:15 2016][main_impl.cpp:430] Day 93 Housing market. Units: 53515 Bidders: 2741  Bids: 354 Accepted: 269 Exits: 24 Awakenings: 300 
	[Tue Feb 16 11:50:35 2016][main_impl.cpp:430] Day 94 Housing market. Units: 53698 Bidders: 2779  Bids: 379 Accepted: 271 Exits: 24 Awakenings: 300 
	[Tue Feb 16 11:50:50 2016][main_impl.cpp:430] Day 95 Housing market. Units: 53801 Bidders: 2806  Bids: 378 Accepted: 272 Exits: 22 Awakenings: 300 
	[Tue Feb 16 11:51:04 2016][main_impl.cpp:430] Day 96 Housing market. Units: 53992 Bidders: 2825  Bids: 369 Accepted: 259 Exits: 17 Awakenings: 300 
	[Tue Feb 16 11:51:20 2016][main_impl.cpp:430] Day 97 Housing market. Units: 54159 Bidders: 2846  Bids: 381 Accepted: 290 Exits: 22 Awakenings: 299 
	[Tue Feb 16 11:51:40 2016][main_impl.cpp:430] Day 98 Housing market. Units: 54317 Bidders: 2868  Bids: 376 Accepted: 257 Exits: 25 Awakenings: 299 
	[Tue Feb 16 11:51:59 2016][main_impl.cpp:430] Day 99 Housing market. Units: 54250 Bidders: 2885  Bids: 386 Accepted: 295 Exits: 28 Awakenings: 300 
	[Tue Feb 16 11:52:16 2016][main_impl.cpp:430] Day 100 Housing market. Units: 54107 Bidders: 2916  Bids: 376 Accepted: 291 Exits: 22 Awakenings: 300 
	[Tue Feb 16 11:52:36 2016][main_impl.cpp:430] Day 101 Housing market. Units: 53987 Bidders: 2952  Bids: 371 Accepted: 286 Exits: 13 Awakenings: 300 
	[Tue Feb 16 11:52:53 2016][main_impl.cpp:430] Day 102 Housing market. Units: 53876 Bidders: 2938  Bids: 366 Accepted: 259 Exits: 24 Awakenings: 300 
	[Tue Feb 16 11:53:08 2016][main_impl.cpp:430] Day 103 Housing market. Units: 53758 Bidders: 2955  Bids: 343 Accepted: 272 Exits: 23 Awakenings: 300 
	[Tue Feb 16 11:53:27 2016][main_impl.cpp:430] Day 104 Housing market. Units: 53745 Bidders: 2993  Bids: 389 Accepted: 282 Exits: 21 Awakenings: 300 
	[Tue Feb 16 11:53:44 2016][main_impl.cpp:430] Day 105 Housing market. Units: 53624 Bidders: 3017  Bids: 356 Accepted: 294 Exits: 19 Awakenings: 300 
	[Tue Feb 16 11:54:04 2016][main_impl.cpp:430] Day 106 Housing market. Units: 53509 Bidders: 3031  Bids: 381 Accepted: 270 Exits: 17 Awakenings: 300 
	[Tue Feb 16 11:54:26 2016][main_impl.cpp:430] Day 107 Housing market. Units: 53472 Bidders: 3047  Bids: 350 Accepted: 275 Exits: 25 Awakenings: 300 
	[Tue Feb 16 11:54:42 2016][main_impl.cpp:430] Day 108 Housing market. Units: 53442 Bidders: 3057  Bids: 383 Accepted: 278 Exits: 22 Awakenings: 300 
	[Tue Feb 16 11:55:00 2016][main_impl.cpp:430] Day 109 Housing market. Units: 53321 Bidders: 3084  Bids: 365 Accepted: 276 Exits: 18 Awakenings: 299 
	[Tue Feb 16 11:55:16 2016][main_impl.cpp:430] Day 110 Housing market. Units: 53207 Bidders: 3095  Bids: 369 Accepted: 274 Exits: 27 Awakenings: 300 
	[Tue Feb 16 11:55:33 2016][main_impl.cpp:430] Day 111 Housing market. Units: 53108 Bidders: 3129  Bids: 381 Accepted: 264 Exits: 21 Awakenings: 300 
	[Tue Feb 16 11:55:54 2016][main_impl.cpp:430] Day 112 Housing market. Units: 53111 Bidders: 3139  Bids: 379 Accepted: 268 Exits: 29 Awakenings: 300 
	[Tue Feb 16 11:56:12 2016][main_impl.cpp:430] Day 113 Housing market. Units: 53097 Bidders: 3169  Bids: 383 Accepted: 263 Exits: 24 Awakenings: 300 
	[Tue Feb 16 11:56:30 2016][main_impl.cpp:430] Day 114 Housing market. Units: 53062 Bidders: 3200  Bids: 384 Accepted: 279 Exits: 19 Awakenings: 300 
	[Tue Feb 16 11:56:49 2016][main_impl.cpp:430] Day 115 Housing market. Units: 52980 Bidders: 3219  Bids: 398 Accepted: 312 Exits: 31 Awakenings: 300 
	[Tue Feb 16 11:57:05 2016][main_impl.cpp:430] Day 116 Housing market. Units: 52941 Bidders: 3233  Bids: 384 Accepted: 256 Exits: 27 Awakenings: 299 
	[Tue Feb 16 11:57:23 2016][main_impl.cpp:430] Day 117 Housing market. Units: 52876 Bidders: 3257  Bids: 367 Accepted: 275 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:57:42 2016][main_impl.cpp:430] Day 118 Housing market. Units: 52760 Bidders: 3266  Bids: 401 Accepted: 284 Exits: 27 Awakenings: 300 
	[Tue Feb 16 11:58:00 2016][main_impl.cpp:430] Day 119 Housing market. Units: 52670 Bidders: 3297  Bids: 387 Accepted: 274 Exits: 20 Awakenings: 300 
	[Tue Feb 16 11:58:18 2016][main_impl.cpp:430] Day 120 Housing market. Units: 52619 Bidders: 3314  Bids: 377 Accepted: 278 Exits: 25 Awakenings: 300 
	[Tue Feb 16 11:58:39 2016][main_impl.cpp:430] Day 121 Housing market. Units: 52562 Bidders: 3330  Bids: 377 Accepted: 272 Exits: 21 Awakenings: 300 
	[Tue Feb 16 11:58:54 2016][main_impl.cpp:430] Day 122 Housing market. Units: 52501 Bidders: 3354  Bids: 381 Accepted: 271 Exits: 16 Awakenings: 300 
	[Tue Feb 16 11:59:16 2016][main_impl.cpp:430] Day 123 Housing market. Units: 52423 Bidders: 3373  Bids: 383 Accepted: 273 Exits: 24 Awakenings: 300 
	[Tue Feb 16 11:59:34 2016][main_impl.cpp:430] Day 124 Housing market. Units: 52332 Bidders: 3395  Bids: 373 Accepted: 260 Exits: 23 Awakenings: 299 
	[Tue Feb 16 11:59:51 2016][main_impl.cpp:430] Day 125 Housing market. Units: 52278 Bidders: 3417  Bids: 390 Accepted: 287 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:00:15 2016][main_impl.cpp:430] Day 126 Housing market. Units: 52183 Bidders: 3441  Bids: 379 Accepted: 242 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:00:33 2016][main_impl.cpp:430] Day 127 Housing market. Units: 52128 Bidders: 3468  Bids: 379 Accepted: 281 Exits: 15 Awakenings: 300 
	[Tue Feb 16 12:00:52 2016][main_impl.cpp:430] Day 128 Housing market. Units: 52077 Bidders: 3495  Bids: 405 Accepted: 279 Exits: 16 Awakenings: 300 
	[Tue Feb 16 12:01:11 2016][main_impl.cpp:430] Day 129 Housing market. Units: 52021 Bidders: 3531  Bids: 362 Accepted: 286 Exits: 17 Awakenings: 299 
	[Tue Feb 16 12:01:29 2016][main_impl.cpp:430] Day 130 Housing market. Units: 51948 Bidders: 3527  Bids: 377 Accepted: 261 Exits: 30 Awakenings: 299 
	[Tue Feb 16 12:01:48 2016][main_impl.cpp:430] Day 131 Housing market. Units: 51886 Bidders: 3551  Bids: 381 Accepted: 271 Exits: 31 Awakenings: 300 
	[Tue Feb 16 12:02:08 2016][main_impl.cpp:430] Day 132 Housing market. Units: 51811 Bidders: 3574  Bids: 391 Accepted: 270 Exits: 18 Awakenings: 298 
	[Tue Feb 16 12:02:27 2016][main_impl.cpp:430] Day 133 Housing market. Units: 51755 Bidders: 3606  Bids: 384 Accepted: 284 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:02:48 2016][main_impl.cpp:430] Day 134 Housing market. Units: 51666 Bidders: 3642  Bids: 389 Accepted: 265 Exits: 27 Awakenings: 300 
	[Tue Feb 16 12:03:06 2016][main_impl.cpp:430] Day 135 Housing market. Units: 51656 Bidders: 3634  Bids: 366 Accepted: 253 Exits: 25 Awakenings: 298 
	[Tue Feb 16 12:03:25 2016][main_impl.cpp:430] Day 136 Housing market. Units: 51620 Bidders: 3667  Bids: 400 Accepted: 266 Exits: 26 Awakenings: 299 
	[Tue Feb 16 12:03:41 2016][main_impl.cpp:430] Day 137 Housing market. Units: 51618 Bidders: 3708  Bids: 382 Accepted: 282 Exits: 31 Awakenings: 300 
	[Tue Feb 16 12:04:00 2016][main_impl.cpp:430] Day 138 Housing market. Units: 51605 Bidders: 3733  Bids: 408 Accepted: 287 Exits: 19 Awakenings: 300 
	[Tue Feb 16 12:04:16 2016][main_impl.cpp:430] Day 139 Housing market. Units: 51481 Bidders: 3760  Bids: 393 Accepted: 266 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:04:31 2016][main_impl.cpp:430] Day 140 Housing market. Units: 51419 Bidders: 3763  Bids: 379 Accepted: 255 Exits: 20 Awakenings: 299 
	[Tue Feb 16 12:04:48 2016][main_impl.cpp:430] Day 141 Housing market. Units: 51398 Bidders: 3813  Bids: 400 Accepted: 275 Exits: 15 Awakenings: 300 
	[Tue Feb 16 12:05:05 2016][main_impl.cpp:430] Day 142 Housing market. Units: 51339 Bidders: 3845  Bids: 403 Accepted: 287 Exits: 30 Awakenings: 300 
	[Tue Feb 16 12:05:23 2016][main_impl.cpp:430] Day 143 Housing market. Units: 51288 Bidders: 3853  Bids: 371 Accepted: 275 Exits: 21 Awakenings: 300 
	[Tue Feb 16 12:05:42 2016][main_impl.cpp:430] Day 144 Housing market. Units: 51215 Bidders: 3871  Bids: 396 Accepted: 279 Exits: 29 Awakenings: 300 
	[Tue Feb 16 12:05:59 2016][main_impl.cpp:430] Day 145 Housing market. Units: 51193 Bidders: 3886  Bids: 379 Accepted: 260 Exits: 29 Awakenings: 300 
	[Tue Feb 16 12:06:18 2016][main_impl.cpp:430] Day 146 Housing market. Units: 51184 Bidders: 3909  Bids: 391 Accepted: 286 Exits: 22 Awakenings: 299 
	[Tue Feb 16 12:06:37 2016][main_impl.cpp:430] Day 147 Housing market. Units: 51112 Bidders: 3935  Bids: 395 Accepted: 259 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:06:56 2016][main_impl.cpp:430] Day 148 Housing market. Units: 51062 Bidders: 3971  Bids: 374 Accepted: 275 Exits: 23 Awakenings: 300 
	[Tue Feb 16 12:07:14 2016][main_impl.cpp:430] Day 149 Housing market. Units: 51005 Bidders: 3979  Bids: 383 Accepted: 252 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:07:38 2016][main_impl.cpp:430] Day 150 Housing market. Units: 50982 Bidders: 4013  Bids: 376 Accepted: 259 Exits: 24 Awakenings: 300 
	[Tue Feb 16 12:07:55 2016][main_impl.cpp:430] Day 151 Housing market. Units: 50949 Bidders: 4046  Bids: 388 Accepted: 284 Exits: 23 Awakenings: 300 
	[Tue Feb 16 12:08:13 2016][main_impl.cpp:430] Day 152 Housing market. Units: 50917 Bidders: 4064  Bids: 375 Accepted: 251 Exits: 25 Awakenings: 300 
	[Tue Feb 16 12:08:32 2016][main_impl.cpp:430] Day 153 Housing market. Units: 50929 Bidders: 4094  Bids: 409 Accepted: 283 Exits: 33 Awakenings: 300 
	[Tue Feb 16 12:08:50 2016][main_impl.cpp:430] Day 154 Housing market. Units: 50911 Bidders: 4124  Bids: 380 Accepted: 269 Exits: 22 Awakenings: 300 
	[Tue Feb 16 12:09:08 2016][main_impl.cpp:430] Day 155 Housing market. Units: 50833 Bidders: 4140  Bids: 393 Accepted: 264 Exits: 28 Awakenings: 299 
	[Tue Feb 16 12:09:26 2016][main_impl.cpp:430] Day 156 Housing market. Units: 50772 Bidders: 4167  Bids: 402 Accepted: 286 Exits: 23 Awakenings: 300 
	[Tue Feb 16 12:09:43 2016][main_impl.cpp:430] Day 157 Housing market. Units: 50706 Bidders: 4189  Bids: 370 Accepted: 272 Exits: 19 Awakenings: 300 
	[Tue Feb 16 12:09:59 2016][main_impl.cpp:430] Day 158 Housing market. Units: 50666 Bidders: 4212  Bids: 385 Accepted: 268 Exits: 19 Awakenings: 300 
	[Tue Feb 16 12:10:16 2016][main_impl.cpp:430] Day 159 Housing market. Units: 50621 Bidders: 4229  Bids: 375 Accepted: 256 Exits: 30 Awakenings: 300 
	[Tue Feb 16 12:10:36 2016][main_impl.cpp:430] Day 160 Housing market. Units: 50583 Bidders: 4268  Bids: 392 Accepted: 279 Exits: 16 Awakenings: 299 
	[Tue Feb 16 12:10:56 2016][main_impl.cpp:430] Day 161 Housing market. Units: 50497 Bidders: 4305  Bids: 394 Accepted: 259 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:11:12 2016][main_impl.cpp:430] Day 162 Housing market. Units: 50462 Bidders: 4333  Bids: 381 Accepted: 256 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:11:31 2016][main_impl.cpp:430] Day 163 Housing market. Units: 50368 Bidders: 4369  Bids: 378 Accepted: 261 Exits: 20 Awakenings: 300 
	[Tue Feb 16 12:11:52 2016][main_impl.cpp:430] Day 164 Housing market. Units: 50331 Bidders: 4388  Bids: 385 Accepted: 275 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:12:10 2016][main_impl.cpp:430] Day 165 Housing market. Units: 50306 Bidders: 4409  Bids: 410 Accepted: 284 Exits: 22 Awakenings: 300 
	[Tue Feb 16 12:12:33 2016][main_impl.cpp:430] Day 166 Housing market. Units: 50254 Bidders: 4429  Bids: 373 Accepted: 249 Exits: 21 Awakenings: 300 
	[Tue Feb 16 12:12:52 2016][main_impl.cpp:430] Day 167 Housing market. Units: 50242 Bidders: 4452  Bids: 412 Accepted: 285 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:13:11 2016][main_impl.cpp:430] Day 168 Housing market. Units: 50168 Bidders: 4490  Bids: 371 Accepted: 238 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:13:31 2016][main_impl.cpp:430] Day 169 Housing market. Units: 50150 Bidders: 4484  Bids: 399 Accepted: 276 Exits: 32 Awakenings: 300 
	[Tue Feb 16 12:13:49 2016][main_impl.cpp:430] Day 170 Housing market. Units: 50113 Bidders: 4536  Bids: 395 Accepted: 269 Exits: 25 Awakenings: 299 
	[Tue Feb 16 12:14:07 2016][main_impl.cpp:430] Day 171 Housing market. Units: 50101 Bidders: 4551  Bids: 383 Accepted: 288 Exits: 19 Awakenings: 300 
	[Tue Feb 16 12:14:24 2016][main_impl.cpp:430] Day 172 Housing market. Units: 50058 Bidders: 4570  Bids: 391 Accepted: 278 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:14:43 2016][main_impl.cpp:430] Day 173 Housing market. Units: 50020 Bidders: 4591  Bids: 360 Accepted: 250 Exits: 23 Awakenings: 299 
	[Tue Feb 16 12:15:07 2016][main_impl.cpp:430] Day 174 Housing market. Units: 49994 Bidders: 4617  Bids: 401 Accepted: 263 Exits: 30 Awakenings: 300 
	[Tue Feb 16 12:15:25 2016][main_impl.cpp:430] Day 175 Housing market. Units: 50001 Bidders: 4655  Bids: 396 Accepted: 254 Exits: 25 Awakenings: 300 
	[Tue Feb 16 12:15:44 2016][main_impl.cpp:430] Day 176 Housing market. Units: 49961 Bidders: 4681  Bids: 374 Accepted: 298 Exits: 24 Awakenings: 300 
	[Tue Feb 16 12:16:09 2016][main_impl.cpp:430] Day 177 Housing market. Units: 49897 Bidders: 4691  Bids: 398 Accepted: 267 Exits: 35 Awakenings: 300 
	[Tue Feb 16 12:16:25 2016][main_impl.cpp:430] Day 178 Housing market. Units: 49855 Bidders: 4721  Bids: 366 Accepted: 248 Exits: 18 Awakenings: 300 
	[Tue Feb 16 12:16:45 2016][main_impl.cpp:430] Day 179 Housing market. Units: 49885 Bidders: 4750  Bids: 394 Accepted: 277 Exits: 20 Awakenings: 300 
	[Tue Feb 16 12:17:00 2016][main_impl.cpp:430] Day 180 Housing market. Units: 49875 Bidders: 4792  Bids: 377 Accepted: 268 Exits: 21 Awakenings: 300 
	[Tue Feb 16 12:17:17 2016][main_impl.cpp:430] Day 181 Housing market. Units: 49839 Bidders: 4791  Bids: 381 Accepted: 282 Exits: 32 Awakenings: 300 
	[Tue Feb 16 12:17:33 2016][main_impl.cpp:430] Day 182 Housing market. Units: 49798 Bidders: 4831  Bids: 375 Accepted: 256 Exits: 19 Awakenings: 300 
	[Tue Feb 16 12:17:52 2016][main_impl.cpp:430] Day 183 Housing market. Units: 49764 Bidders: 4833  Bids: 382 Accepted: 252 Exits: 30 Awakenings: 300 
	[Tue Feb 16 12:18:10 2016][main_impl.cpp:430] Day 184 Housing market. Units: 49680 Bidders: 4886  Bids: 374 Accepted: 266 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:18:27 2016][main_impl.cpp:430] Day 185 Housing market. Units: 49650 Bidders: 4908  Bids: 376 Accepted: 255 Exits: 34 Awakenings: 300 
	[Tue Feb 16 12:18:45 2016][main_impl.cpp:430] Day 186 Housing market. Units: 49639 Bidders: 4929  Bids: 378 Accepted: 269 Exits: 29 Awakenings: 300 
	[Tue Feb 16 12:19:07 2016][main_impl.cpp:430] Day 187 Housing market. Units: 49576 Bidders: 4966  Bids: 382 Accepted: 236 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:19:22 2016][main_impl.cpp:430] Day 188 Housing market. Units: 49537 Bidders: 5010  Bids: 376 Accepted: 266 Exits: 11 Awakenings: 300 
	[Tue Feb 16 12:19:40 2016][main_impl.cpp:430] Day 189 Housing market. Units: 49482 Bidders: 5036  Bids: 386 Accepted: 250 Exits: 26 Awakenings: 299 
	[Tue Feb 16 12:20:03 2016][main_impl.cpp:430] Day 190 Housing market. Units: 49490 Bidders: 5074  Bids: 374 Accepted: 260 Exits: 24 Awakenings: 300 
	[Tue Feb 16 12:20:22 2016][main_impl.cpp:430] Day 191 Housing market. Units: 49503 Bidders: 5117  Bids: 396 Accepted: 262 Exits: 22 Awakenings: 300 
	[Tue Feb 16 12:20:39 2016][main_impl.cpp:430] Day 192 Housing market. Units: 49474 Bidders: 5162  Bids: 391 Accepted: 288 Exits: 21 Awakenings: 300 
	[Tue Feb 16 12:21:03 2016][main_impl.cpp:430] Day 193 Housing market. Units: 49414 Bidders: 5181  Bids: 403 Accepted: 248 Exits: 29 Awakenings: 300 
	[Tue Feb 16 12:21:22 2016][main_impl.cpp:430] Day 194 Housing market. Units: 49426 Bidders: 5202  Bids: 395 Accepted: 273 Exits: 30 Awakenings: 299 
	[Tue Feb 16 12:21:40 2016][main_impl.cpp:430] Day 195 Housing market. Units: 49392 Bidders: 5215  Bids: 383 Accepted: 284 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:22:00 2016][main_impl.cpp:430] Day 196 Housing market. Units: 49399 Bidders: 5228  Bids: 376 Accepted: 256 Exits: 32 Awakenings: 300 
	[Tue Feb 16 12:22:22 2016][main_impl.cpp:430] Day 197 Housing market. Units: 49411 Bidders: 5267  Bids: 387 Accepted: 278 Exits: 31 Awakenings: 300 
	[Tue Feb 16 12:22:45 2016][main_impl.cpp:430] Day 198 Housing market. Units: 49404 Bidders: 5282  Bids: 368 Accepted: 265 Exits: 29 Awakenings: 300 
	[Tue Feb 16 12:23:04 2016][main_impl.cpp:430] Day 199 Housing market. Units: 49355 Bidders: 5304  Bids: 378 Accepted: 249 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:23:26 2016][main_impl.cpp:430] Day 200 Housing market. Units: 49343 Bidders: 5333  Bids: 381 Accepted: 260 Exits: 25 Awakenings: 300 
	[Tue Feb 16 12:23:48 2016][main_impl.cpp:430] Day 201 Housing market. Units: 49376 Bidders: 5364  Bids: 382 Accepted: 247 Exits: 33 Awakenings: 300 
	[Tue Feb 16 12:24:09 2016][main_impl.cpp:430] Day 202 Housing market. Units: 49375 Bidders: 5414  Bids: 395 Accepted: 253 Exits: 18 Awakenings: 300 
	[Tue Feb 16 12:24:30 2016][main_impl.cpp:430] Day 203 Housing market. Units: 49308 Bidders: 5479  Bids: 404 Accepted: 263 Exits: 24 Awakenings: 300 
	[Tue Feb 16 12:24:49 2016][main_impl.cpp:430] Day 204 Housing market. Units: 49289 Bidders: 5501  Bids: 381 Accepted: 257 Exits: 27 Awakenings: 300 
	[Tue Feb 16 12:25:10 2016][main_impl.cpp:430] Day 205 Housing market. Units: 49287 Bidders: 5516  Bids: 412 Accepted: 263 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:25:28 2016][main_impl.cpp:430] Day 206 Housing market. Units: 49269 Bidders: 5565  Bids: 395 Accepted: 268 Exits: 24 Awakenings: 300 
	[Tue Feb 16 12:25:47 2016][main_impl.cpp:430] Day 207 Housing market. Units: 49239 Bidders: 5591  Bids: 405 Accepted: 280 Exits: 27 Awakenings: 300 
	[Tue Feb 16 12:26:06 2016][main_impl.cpp:430] Day 208 Housing market. Units: 49210 Bidders: 5605  Bids: 398 Accepted: 254 Exits: 33 Awakenings: 300 
	[Tue Feb 16 12:26:32 2016][main_impl.cpp:430] Day 209 Housing market. Units: 49215 Bidders: 5611  Bids: 401 Accepted: 250 Exits: 21 Awakenings: 300 
	[Tue Feb 16 12:26:47 2016][main_impl.cpp:430] Day 210 Housing market. Units: 49228 Bidders: 5656  Bids: 399 Accepted: 285 Exits: 25 Awakenings: 300 
	[Tue Feb 16 12:27:06 2016][main_impl.cpp:430] Day 211 Housing market. Units: 49145 Bidders: 5685  Bids: 395 Accepted: 247 Exits: 29 Awakenings: 300 
	[Tue Feb 16 12:27:25 2016][main_impl.cpp:430] Day 212 Housing market. Units: 49110 Bidders: 5688  Bids: 406 Accepted: 265 Exits: 29 Awakenings: 300 
	[Tue Feb 16 12:27:44 2016][main_impl.cpp:430] Day 213 Housing market. Units: 49108 Bidders: 5743  Bids: 407 Accepted: 289 Exits: 23 Awakenings: 300 
	[Tue Feb 16 12:28:03 2016][main_impl.cpp:430] Day 214 Housing market. Units: 49163 Bidders: 5769  Bids: 399 Accepted: 260 Exits: 19 Awakenings: 300 
	[Tue Feb 16 12:28:22 2016][main_impl.cpp:430] Day 215 Housing market. Units: 49147 Bidders: 5775  Bids: 395 Accepted: 269 Exits: 27 Awakenings: 300 
	[Tue Feb 16 12:28:40 2016][main_impl.cpp:430] Day 216 Housing market. Units: 49147 Bidders: 5798  Bids: 408 Accepted: 266 Exits: 33 Awakenings: 300 
	[Tue Feb 16 12:28:57 2016][main_impl.cpp:430] Day 217 Housing market. Units: 49125 Bidders: 5830  Bids: 406 Accepted: 283 Exits: 23 Awakenings: 300 
	[Tue Feb 16 12:29:15 2016][main_impl.cpp:430] Day 218 Housing market. Units: 49083 Bidders: 5843  Bids: 384 Accepted: 255 Exits: 23 Awakenings: 300 
	[Tue Feb 16 12:29:31 2016][main_impl.cpp:430] Day 219 Housing market. Units: 49046 Bidders: 5867  Bids: 392 Accepted: 263 Exits: 35 Awakenings: 300 
	[Tue Feb 16 12:29:47 2016][main_impl.cpp:430] Day 220 Housing market. Units: 49022 Bidders: 5895  Bids: 384 Accepted: 280 Exits: 27 Awakenings: 300 
	[Tue Feb 16 12:30:06 2016][main_impl.cpp:430] Day 221 Housing market. Units: 49033 Bidders: 5922  Bids: 386 Accepted: 247 Exits: 22 Awakenings: 300 
	[Tue Feb 16 12:30:23 2016][main_impl.cpp:430] Day 222 Housing market. Units: 49085 Bidders: 5962  Bids: 391 Accepted: 250 Exits: 17 Awakenings: 300 
	[Tue Feb 16 12:30:43 2016][main_impl.cpp:430] Day 223 Housing market. Units: 49072 Bidders: 5997  Bids: 387 Accepted: 276 Exits: 22 Awakenings: 300 
	[Tue Feb 16 12:31:01 2016][main_impl.cpp:430] Day 224 Housing market. Units: 49041 Bidders: 6048  Bids: 418 Accepted: 252 Exits: 26 Awakenings: 299 
	[Tue Feb 16 12:31:15 2016][main_impl.cpp:430] Day 225 Housing market. Units: 49065 Bidders: 6065  Bids: 374 Accepted: 256 Exits: 21 Awakenings: 300 
	[Tue Feb 16 12:31:34 2016][main_impl.cpp:430] Day 226 Housing market. Units: 49019 Bidders: 6105  Bids: 445 Accepted: 272 Exits: 20 Awakenings: 300 
	[Tue Feb 16 12:31:52 2016][main_impl.cpp:430] Day 227 Housing market. Units: 48994 Bidders: 6137  Bids: 374 Accepted: 267 Exits: 31 Awakenings: 300 
	[Tue Feb 16 12:32:11 2016][main_impl.cpp:430] Day 228 Housing market. Units: 48949 Bidders: 6148  Bids: 415 Accepted: 262 Exits: 24 Awakenings: 299 
	[Tue Feb 16 12:32:28 2016][main_impl.cpp:430] Day 229 Housing market. Units: 48904 Bidders: 6184  Bids: 374 Accepted: 273 Exits: 24 Awakenings: 299 
	[Tue Feb 16 12:32:45 2016][main_impl.cpp:430] Day 230 Housing market. Units: 48924 Bidders: 6201  Bids: 394 Accepted: 262 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:33:05 2016][main_impl.cpp:430] Day 231 Housing market. Units: 48916 Bidders: 6242  Bids: 390 Accepted: 286 Exits: 17 Awakenings: 300 
	[Tue Feb 16 12:33:24 2016][main_impl.cpp:430] Day 232 Housing market. Units: 48933 Bidders: 6246  Bids: 398 Accepted: 271 Exits: 24 Awakenings: 299 
	[Tue Feb 16 12:33:43 2016][main_impl.cpp:430] Day 233 Housing market. Units: 48871 Bidders: 6276  Bids: 371 Accepted: 252 Exits: 26 Awakenings: 300 
	[Tue Feb 16 12:34:03 2016][main_impl.cpp:430] Day 234 Housing market. Units: 48873 Bidders: 6304  Bids: 403 Accepted: 257 Exits: 24 Awakenings: 299 
	[Tue Feb 16 12:34:26 2016][main_impl.cpp:430] Day 235 Housing market. Units: 48869 Bidders: 6342  Bids: 380 Accepted: 286 Exits: 27 Awakenings: 300 
	[Tue Feb 16 12:34:45 2016][main_impl.cpp:430] Day 236 Housing market. Units: 48777 Bidders: 6368  Bids: 407 Accepted: 254 Exits: 23 Awakenings: 299 
	[Tue Feb 16 12:35:05 2016][main_impl.cpp:430] Day 237 Housing market. Units: 48752 Bidders: 6375  Bids: 355 Accepted: 250 Exits: 29 Awakenings: 300 
	[Tue Feb 16 12:35:27 2016][main_impl.cpp:430] Day 238 Housing market. Units: 48763 Bidders: 6395  Bids: 399 Accepted: 267 Exits: 29 Awakenings: 299 
	[Tue Feb 16 12:35:45 2016][main_impl.cpp:430] Day 239 Housing market. Units: 48714 Bidders: 6437  Bids: 376 Accepted: 242 Exits: 29 Awakenings: 300 
	[Tue Feb 16 12:36:04 2016][main_impl.cpp:430] Day 240 Housing market. Units: 48278 Bidders: 6473  Bids: 383 Accepted: 266 Exits: 20 Awakenings: 298 
	[Tue Feb 16 12:36:22 2016][main_impl.cpp:430] Day 241 Housing market. Units: 47777 Bidders: 6514  Bids: 393 Accepted: 260 Exits: 34 Awakenings: 299 
	[Tue Feb 16 12:36:42 2016][main_impl.cpp:430] Day 242 Housing market. Units: 47277 Bidders: 6551  Bids: 357 Accepted: 226 Exits: 19 Awakenings: 300 
	[Tue Feb 16 12:36:59 2016][main_impl.cpp:430] Day 243 Housing market. Units: 46808 Bidders: 6569  Bids: 383 Accepted: 303 Exits: 20 Awakenings: 299 
	[Tue Feb 16 12:37:22 2016][main_impl.cpp:430] Day 244 Housing market. Units: 46272 Bidders: 6619  Bids: 389 Accepted: 283 Exits: 23 Awakenings: 300 
	[Tue Feb 16 12:37:44 2016][main_impl.cpp:430] Day 245 Housing market. Units: 45724 Bidders: 6621  Bids: 343 Accepted: 236 Exits: 24 Awakenings: 300 
	[Tue Feb 16 12:38:07 2016][main_impl.cpp:430] Day 246 Housing market. Units: 45246 Bidders: 6639  Bids: 335 Accepted: 271 Exits: 22 Awakenings: 300 
	[Tue Feb 16 12:38:33 2016][main_impl.cpp:430] Day 247 Housing market. Units: 44736 Bidders: 6682  Bids: 355 Accepted: 258 Exits: 25 Awakenings: 300 
	[Tue Feb 16 12:39:00 2016][main_impl.cpp:430] Day 248 Housing market. Units: 44201 Bidders: 6704  Bids: 345 Accepted: 240 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:39:18 2016][main_impl.cpp:430] Day 249 Housing market. Units: 43707 Bidders: 6725  Bids: 316 Accepted: 239 Exits: 28 Awakenings: 300 
	[Tue Feb 16 12:39:42 2016][main_impl.cpp:430] Day 250 Housing market. Units: 43280 Bidders: 6760  Bids: 351 Accepted: 240 Exits: 24 Awakenings: 300 
	[Tue Feb 16 12:40:05 2016][main_impl.cpp:430] Day 251 Housing market. Units: 42798 Bidders: 6814  Bids: 316 Accepted: 229 Exits: 24 Awakenings: 300 
	[Tue Feb 16 12:40:29 2016][main_impl.cpp:430] Day 252 Housing market. Units: 42350 Bidders: 6849  Bids: 349 Accepted: 240 Exits: 33 Awakenings: 300 
	[Tue Feb 16 12:40:56 2016][main_impl.cpp:430] Day 253 Housing market. Units: 41870 Bidders: 6933  Bids: 324 Accepted: 256 Exits: 27 Awakenings: 300 
	[Tue Feb 16 12:41:21 2016][main_impl.cpp:430] Day 254 Housing market. Units: 41437 Bidders: 6948  Bids: 345 Accepted: 236 Exits: 29 Awakenings: 299 
	[Tue Feb 16 12:41:47 2016][main_impl.cpp:430] Day 255 Housing market. Units: 40977 Bidders: 6999  Bids: 356 Accepted: 250 Exits: 25 Awakenings: 299 
	[Tue Feb 16 12:42:10 2016][main_impl.cpp:430] Day 256 Housing market. Units: 40469 Bidders: 7029  Bids: 312 Accepted: 229 Exits: 31 Awakenings: 299 
	[Tue Feb 16 12:42:37 2016][main_impl.cpp:430] Day 257 Housing market. Units: 40020 Bidders: 7063  Bids: 327 Accepted: 209 Exits: 21 Awakenings: 298 
	[Tue Feb 16 12:43:06 2016][main_impl.cpp:430] Day 258 Housing market. Units: 39563 Bidders: 7106  Bids: 331 Accepted: 230 Exits: 37 Awakenings: 299 
	[Tue Feb 16 12:43:37 2016][main_impl.cpp:430] Day 259 Housing market. Units: 39142 Bidders: 7146  Bids: 328 Accepted: 211 Exits: 43 Awakenings: 300 
	[Tue Feb 16 12:44:11 2016][main_impl.cpp:430] Day 260 Housing market. Units: 38686 Bidders: 7221  Bids: 362 Accepted: 262 Exits: 33 Awakenings: 300 
	[Tue Feb 16 12:44:42 2016][main_impl.cpp:430] Day 261 Housing market. Units: 38193 Bidders: 7267  Bids: 331 Accepted: 237 Exits: 33 Awakenings: 300 
	[Tue Feb 16 12:45:12 2016][main_impl.cpp:430] Day 262 Housing market. Units: 37768 Bidders: 7283  Bids: 334 Accepted: 207 Exits: 33 Awakenings: 300 
	[Tue Feb 16 12:45:47 2016][main_impl.cpp:430] Day 263 Housing market. Units: 37337 Bidders: 7337  Bids: 363 Accepted: 246 Exits: 37 Awakenings: 300 
	[Tue Feb 16 12:46:19 2016][main_impl.cpp:430] Day 264 Housing market. Units: 36890 Bidders: 7380  Bids: 349 Accepted: 240 Exits: 36 Awakenings: 300 
	[Tue Feb 16 12:46:50 2016][main_impl.cpp:430] Day 265 Housing market. Units: 36433 Bidders: 7427  Bids: 340 Accepted: 248 Exits: 32 Awakenings: 299 
	[Tue Feb 16 12:47:24 2016][main_impl.cpp:430] Day 266 Housing market. Units: 35985 Bidders: 7465  Bids: 323 Accepted: 221 Exits: 37 Awakenings: 300 
	[Tue Feb 16 12:47:59 2016][main_impl.cpp:430] Day 267 Housing market. Units: 35543 Bidders: 7493  Bids: 336 Accepted: 238 Exits: 40 Awakenings: 300 
	[Tue Feb 16 12:48:30 2016][main_impl.cpp:430] Day 268 Housing market. Units: 35114 Bidders: 7546  Bids: 336 Accepted: 221 Exits: 43 Awakenings: 300 
	[Tue Feb 16 12:49:03 2016][main_impl.cpp:430] Day 269 Housing market. Units: 34721 Bidders: 7597  Bids: 342 Accepted: 219 Exits: 40 Awakenings: 299 
	[Tue Feb 16 12:49:40 2016][main_impl.cpp:430] Day 270 Housing market. Units: 34251 Bidders: 7649  Bids: 348 Accepted: 226 Exits: 41 Awakenings: 300 
	[Tue Feb 16 12:50:10 2016][main_impl.cpp:430] Day 271 Housing market. Units: 33848 Bidders: 7694  Bids: 364 Accepted: 225 Exits: 36 Awakenings: 300 
	[Tue Feb 16 12:50:45 2016][main_impl.cpp:430] Day 272 Housing market. Units: 33423 Bidders: 7750  Bids: 351 Accepted: 220 Exits: 34 Awakenings: 300 
	[Tue Feb 16 12:51:20 2016][main_impl.cpp:430] Day 273 Housing market. Units: 32989 Bidders: 7804  Bids: 358 Accepted: 228 Exits: 41 Awakenings: 300 
	[Tue Feb 16 12:51:56 2016][main_impl.cpp:430] Day 274 Housing market. Units: 32568 Bidders: 7835  Bids: 347 Accepted: 221 Exits: 51 Awakenings: 300 
	[Tue Feb 16 12:52:32 2016][main_impl.cpp:430] Day 275 Housing market. Units: 32177 Bidders: 7870  Bids: 358 Accepted: 219 Exits: 42 Awakenings: 300 
	[Tue Feb 16 12:53:11 2016][main_impl.cpp:430] Day 276 Housing market. Units: 31742 Bidders: 7916  Bids: 355 Accepted: 241 Exits: 48 Awakenings: 300 
	[Tue Feb 16 12:53:51 2016][main_impl.cpp:430] Day 277 Housing market. Units: 31318 Bidders: 7937  Bids: 350 Accepted: 226 Exits: 52 Awakenings: 300 
	[Tue Feb 16 12:54:24 2016][main_impl.cpp:430] Day 278 Housing market. Units: 30939 Bidders: 7973  Bids: 381 Accepted: 213 Exits: 63 Awakenings: 300 
	[Tue Feb 16 12:55:00 2016][main_impl.cpp:430] Day 279 Housing market. Units: 30539 Bidders: 8026  Bids: 366 Accepted: 214 Exits: 52 Awakenings: 300 
	[Tue Feb 16 12:55:36 2016][main_impl.cpp:430] Day 280 Housing market. Units: 30143 Bidders: 8069  Bids: 370 Accepted: 217 Exits: 49 Awakenings: 300 
	[Tue Feb 16 12:56:12 2016][main_impl.cpp:430] Day 281 Housing market. Units: 29737 Bidders: 8113  Bids: 352 Accepted: 220 Exits: 60 Awakenings: 300 
	[Tue Feb 16 12:56:44 2016][main_impl.cpp:430] Day 282 Housing market. Units: 29298 Bidders: 8150  Bids: 365 Accepted: 218 Exits: 54 Awakenings: 298 
	[Tue Feb 16 12:57:13 2016][main_impl.cpp:430] Day 283 Housing market. Units: 28900 Bidders: 8187  Bids: 373 Accepted: 229 Exits: 53 Awakenings: 300 
	[Tue Feb 16 12:57:45 2016][main_impl.cpp:430] Day 284 Housing market. Units: 28533 Bidders: 8215  Bids: 363 Accepted: 220 Exits: 54 Awakenings: 300 
	[Tue Feb 16 12:58:20 2016][main_impl.cpp:430] Day 285 Housing market. Units: 28131 Bidders: 8253  Bids: 390 Accepted: 223 Exits: 59 Awakenings: 300 
	[Tue Feb 16 12:58:53 2016][main_impl.cpp:430] Day 286 Housing market. Units: 27726 Bidders: 8291  Bids: 361 Accepted: 231 Exits: 54 Awakenings: 299 
	[Tue Feb 16 12:59:28 2016][main_impl.cpp:430] Day 287 Housing market. Units: 27385 Bidders: 8328  Bids: 351 Accepted: 199 Exits: 42 Awakenings: 300 
	[Tue Feb 16 12:59:57 2016][main_impl.cpp:430] Day 288 Housing market. Units: 26955 Bidders: 8367  Bids: 396 Accepted: 218 Exits: 69 Awakenings: 300 
	[Tue Feb 16 13:00:27 2016][main_impl.cpp:430] Day 289 Housing market. Units: 26545 Bidders: 8423  Bids: 375 Accepted: 223 Exits: 57 Awakenings: 300 
	[Tue Feb 16 13:00:59 2016][main_impl.cpp:430] Day 290 Housing market. Units: 26178 Bidders: 8448  Bids: 393 Accepted: 203 Exits: 53 Awakenings: 300 
	[Tue Feb 16 13:01:28 2016][main_impl.cpp:430] Day 291 Housing market. Units: 25800 Bidders: 8502  Bids: 400 Accepted: 210 Exits: 58 Awakenings: 300 

      
