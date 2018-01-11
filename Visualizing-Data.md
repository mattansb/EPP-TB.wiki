# Visualizing Data
After importing your data into MATLAB (using the `epp_load()` or `epp_erplab_import()` functions), you are now ready to plot your Grand Average ERPs.

 @[toc]
 
----------

 ## Plotting Basic Grand Average ERPs
In order to plot your data you will need to define which conditions and electrodes you wish to plot.

For example, if you want to plot data stored in the `ERPs` structure, from the *FREQ* and *INFREQ* conditions, from electrodes 70, 71, 74, 75, 76, 82 and 83:
```
epp_plotgrands(ERPs, {'FREQ','INFREQ'}, [70 71 74 75 76 82 83]);
```
After this function completes it's run, you will have a basic plot that looks like this:

![Simple Plot][1]
 
 ### Plotting Variance
Since you have multi-subject data, why not plot the between-subject variance of each condition's ERP?

Do this by one of the following name-value pair:
 - `'errorType', 'SD'` to plot the Std. Deviation around the average plot.
 - `'errorType', 'SE'` to plot the Std. Error.
 - `'errorType', 'CI95'` to plot a 95% confidence interval.

For example, plotting the same lot as above, with a 90% CI:
 ```
 epp_plotgrands(ERPs, {'FREQ','INFREQ'}, [70 71 74 75 76 82 83],...
    'errorType', 'CI90');
 ```
 will produce this beautiful plot:
 ![Simple Plot w/ CI][2]
 
 ### Minus is up?
 For some reason, having the Y-axis reversed in ERP plots is still a thing.
  ```
 epp_plotgrands(ERPs, {'FREQ','INFREQ'}, [70 71 74 75 76 82 83],...
    'errorType', 'CI90'...
    'minusUp',true);
 ```
 ![Simple Plot (minus up?)][3]
 
 ## Plotting Butterfly Plots
 
 Use the `epp_plotbutterfly()` function to plot some butterfly plots!
 
 For example:
 ```
 epp_plotbutterfly(ERPs, {'FREQ','INFREQ'}, [70 71 74 75 76 82 83]);
 ```
 ![Butterfly Plot][4]
 (Note that these are not real data; real data would have much more variance)
 
 ## Exporting to R
 
Once you have plotted you grand averages and errors, you can export your plot to R for further formatting using [ggplot][5]. To do this, simply add the `'R'` name-value pair:  
 ```
 epp_plotgrands(ERPs, {'FREQ','INFREQ'}, [70 71 74 75 76 82 83],...
    'errorType', 'CI90'...
    'minusUp',true,
    'R', true);
 ```  
 This will add two files to your current Matlab directory:
 - **erpplot_[datetime]_data.csv** - a `.csv` file to be called in R.
 - **erpplot_[datetime]_code.R** - some `R` code the will plot your ERPs, which you can build upon.
 
----------

 ## Notes


  [1]: https://mfr.osf.io/export?url=https://osf.io/mfskg/?action=download%26direct%26mode=render&initialWidth=848&childId=mfrIframe&format=1200x1200.jpeg
  [2]: https://mfr.osf.io/export?url=https://osf.io/vp94k/?action=download%26direct%26mode=render&initialWidth=848&childId=mfrIframe&format=1200x1200.jpeg
  [3]: https://mfr.osf.io/export?url=https://osf.io/eeh9n/?action=download%26direct%26mode=render&initialWidth=848&childId=mfrIframe&format=1200x1200.jpeg
  [4]: https://mfr.osf.io/export?url=https://osf.io/3jqd3/?action=download%26direct%26mode=render&initialWidth=848&childId=mfrIframe&format=1200x1200.jpeg
  [5]: http://docs.ggplot2.org