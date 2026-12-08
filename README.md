# Digital Storage Batch Analyzer - Feature Version

## Purpose
A Python command-line tool that calculates total batch file size in MB and GB, checks if the files fit within available storage, and estimates transfer time and duration category based on connection speed.

## How to Run
```bash
python Lab11.py
```

## Sample Input & Output
**Input:**
- Number of files: `2`
- Available storage (GB): `10`
- Transfer speed (Mbps): `50`
- Size of file 1 (MB): `1024`
- Size of file 2 (MB): `2048`

**Output:**
```text
----- STORAGE REPORT -----
Total files: 2
Total size (MB): 3072.0
Total size (GB): 3.0
Transfer time (seconds): 491.52
Storage result: FITS
Remaining GB: 7.0
Transfer category: moderate
--------------------------
Analysis completed.
```

## Author
Anas Qadir
