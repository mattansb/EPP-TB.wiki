# Getting Started
@[toc]

----------

## Importing data from NetStation

### Exporting from files from NetStation
***After*** completing your pre-processing pipe-line in NetStation, export your data into a 3D-Array MATLAB file (`.mat`) using a file export tool. This can be done in one of two ways: 
 - Using individual subject files (output will have as many `.mat` files as there are subjects; **RECOMNDED**)
 - Using a combined file (output will have 1 `.mat` file; **NOT RECOMNDED**)

### Importing Data to Matlab
Importing is done using the `epp_load()` command. This function has 3 input arguments:
 - **type**: 'multi' or 'combined'.
 - **number of channels** used in the data.
 - **baseline**: negative if baseline is pre-event or positive if post-event.
For example, if loading individual files, with data from 128 channels, baseline of 200ms pre-stim:
```
ERPs = epp_load('multi', 128, -200);
```

When executing this function, you will be prompt to select multiple `.mat` data files:
![Data selection window][1]

If you selected 5 files to load, you will be updated via command window of progress of loading:
```
Loading file 1 (of 5)...Done!
Loading file 2 (of 5)...Done!
Loading file 3 (of 5)...Done!
Loading file 4 (of 5)...Done!
Loading file 5 (of 5)...Done!
Done!
```


The output structure is built as shown bellow:
![Data selection window][2]
With IDs based on the `.mat` file names (**NOTE** that if you loaded a combined file, you will not have IDs, and these will have to be inserted manually by you!).

## Importing from ERPLAB
Load all erp data sets into ERPLAB, then run the following function:
```
ERPs = epp_erplab_import(ALLERP);
```

----------

  [1]: https://mfr.osf.io/export?url=https://osf.io/beu2m/?action=download%26direct%26mode=render&initialWidth=848&childId=mfrIframe&format=1200x1200.jpeg
  [2]: https://mfr.osf.io/export?url=https://osf.io/y7pky/?action=download%26direct%26mode=render&initialWidth=848&childId=mfrIframe&format=1200x1200.jpeg