This project loads ECG (Electrocardiogram) data and its corresponding annotations, then visualizes the signal with marked annotation points. It helps in analyzing heart signal patterns easily.
Features:


1. Loads ECG data and annotations from CSV files

2. Plots the complete ECG signal

3. Highlights annotation points on the graph

4.Provides a zoomed-in view for detailed analysis

Usage:
Place your ECG data file (e.g., 118e24.csv) and annotation file (e.g., 118e24_ann.csv) in the same folder.

Run the Python script.
The script will display full and zoomed-in ECG plots with annotation markers.

Function Used:
load_visualise(data_file, annotations_file) – loads, plots, and returns ECG data and annotations.

Requirements:

Python
Matplotlib
heartpy (import heartpy as hp)

