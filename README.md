# Project Title: 

Time-lapse image analysis reveals trigger-dependent differences in ASC speck lifetime in the NLRP3 inflammasome

# Data: 

For each inflammasome trigger - ATP, MSU and nigericin – ASC-GFP-specks were imaged across five plates, each consisting of two wells per trigger. Each well contained 12 fields of view, and each field comprised of 49 frames. 

## Scripts: 

- Calibration.ipynb: 

To further validate the estimated parameters, this script is used to count ASC-GFP-specks in two randomly selected time series, one each from ATP or nigericin-treated cells. Each time series consisted of 49 consecutive frames. Results were then compared to counts performed using FIJI (Figure 1.B-C in the manuscript).

- Detection_Tracking.ipynb: 

This script analyzes all 49 images corresponding to each of the 12 fields of view within a well (example Fig. 3). For each well, it generates an output folder named after the format: "WellCode"-"Technical Replicate number". Inside each folder, 12 .csv files are created, one for each field of view. Each .csv file records the detected speck index, the frame in which the speck first appears, and its lifespan. 

- merge.ipnyb:

This script merges .csv files from Detection_Tracking.ipynb into three merged files, each for ATP, MSU, and nigericin.

- Heatmaps.ipynb: 

The script plots heatmaps of specks life-cycle vs the number of the frame in which the speck first appeared.
The heat map is normalized based on the total number of detected specks for each trigger (Fig. 6).

- Histograms.ipnyb: 

Plots and saves histograms of speck lifetimes for each trigger (Fig. 5).

- Ranksum_test.ipynb:

This script performs the Wilcoxon rank-sum test on three arrays, one per trigger. Each array contains five entries and each entry represents the 90th percentile of the truncated lifecycles from a single experimental replicate. To compute each experimental replicate, data from the technical replicates were combined.

- average number of specks per well per stimuli.ipynb:

This script plots average number of specks per well. For each trigger, we have 5 wells (2 replicates each) to average (Fig. 4).

# How to Run:

 - Run Detection_Tracking.ipynb 
 - Run merge.ipynb
 - Run the analyses scripts including Heatmaps.ipynb, Histograms.ipnyb and Ranksum_test.ipynb

# Authors:

- Niloofar Nikaein
- Oleksandr Kotlyar


