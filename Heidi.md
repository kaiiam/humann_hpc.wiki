## Running samples for Heidi Steiner.

20 Gut samples:

## Failures in initial run:

1)
```
Karnes-5-2_UA-NGsp-fastq_Karnes-F10-U070_Karnes-F10_S276_R1_001.fastq.gz
zlib.error: Error -3 while decompressing data: invalid block type

This might indicate a compromised data file try:

gunzip -c Karnes-5-2_UA-NGsp-fastq_Karnes-F10-U070_Karnes-F10_S276_R1_001.fastq.gz | head -n 100

File is fine might just need to rerun. 
```


2) 

```
Karnes-7-1_UA-NGsp-fastq_Karnes-B09-U021_Karnes-B09_S279_R1_001.fastq.gz
Output files will be written to: /xdisk/bhurwitz/mig2020/rsgrps/bhurwitz/kai/humann_hpc/results
Decompressing gzipped file ...

Critical Error: Unable to unzip input file: /xdisk/bhurwitz/mig2020/rsgrps/bhurwitz/heidi/karnes_metagenomes/Karnes-7-1_UA-NGsp-fastq_Karnes-B09-U021_Karnes-B09_S279_R1_001.fastq.gz
CRITICAL ERROR: Unable to use gzipped input file.  Please check the format of the input file.
Detailed performance metrics for this job will be available at https://metrics.hpc.arizona.edu/#job_viewer?action=show&realm=SUPREMM&resource_id=73&local_job_id=3462136 by 8am on 2022/04/22.
```