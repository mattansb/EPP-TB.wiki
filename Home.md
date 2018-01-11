# Introduction
ERP Post-Processing (EPP) ToolBox is a collection of Matlab functions which allow researchers to visualize and quantify ERP data that has been collected and pre-processed with EGI's NetStation or with ERPLAB (See [Getting Started][1]).

@[toc]

----------
## Visualizing
Using this tool-set allows for *simple and fast* creation of Grand Average ERPs with the option of plotting errors (Std / SE / CI) ERP plots.

For example:
![Sample of Grand Average ERPs][2]
(See [Visualizing Data][3].)
## Quantifying
All quantifying functions are based on Chapter 9 in Steven J. Luck's book [*An introduction to the event-related potential technique* (2014, MIT press)][4], with additional latency measures based on 
[Kiesel, Miller, Jolicœur & Brisson's 2008 paper: *Measurement of ERP latency differences: A comparison of single‐participant and jackknife‐based scoring methods*][5].

(See [Quantifying Data][6].)

### NetStation Alternative
This tool-set provides all the same quantifying functions as NetStation's statistical extraction tool (e.g. mean-amplitude, peak amplitude and latency), but allows for quick selection of conditions and montages, with the added benefit of the option to visualize quantifying data:

![Output FAL results][7]

### ERPLAB Alternative
This tool-set contains quantifying tools similar to those available through the ERPLAB toolbox (e.g. area, integral, fractional area latency) without having to pro-process EEG data in EEGLAB environment.

----------

## Notes

 - All functions were built using Matlab R2015a.
 - **Feel free to comment, report bugs, and suggest further development through the [Community & Collaboration component][8].**

### Requirements

 - EPP requires the following toolboxes to work (all part of the basic Matlab package):
    - Financial Toolbox
    - Statistics and Machine Learning Toolbox
    - Model-Based Calibration Toolbox
    - Symbolic Math Toolbox
 - For importing (or exporting) data sets from (or to) ERPLAB:
    - eeglab (v13.5.4b or higher)
    - ERPLAB (v5.0.0.0 or higher)
    

  [1]: https://osf.io/ts4qe/wiki/Getting%20Started/
  [2]: https://mfr.osf.io/export?url=https://osf.io/qhj7b/?action=download%26direct%26mode=render&initialWidth=848&childId=mfrIframe&format=1200x1200.jpeg
  [3]: https://osf.io/ts4qe/wiki/Visualizing%20Data/
  [4]: https://mitpress.mit.edu/books/introduction-event-related-potential-technique
  [5]: http://onlinelibrary.wiley.com/doi/10.1111/j.1469-8986.2007.00618.x/full
  [6]: https://osf.io/ts4qe/wiki/Quantifying%20Data/
  [7]: https://mfr.osf.io/export?url=https://osf.io/cjxn7/?action=download%26direct%26mode=render&initialWidth=848&childId=mfrIframe&format=1200x1200.jpeg
  [8]: https://osf.io/fqzeg/
  