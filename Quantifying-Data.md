# Quantifying Data
All quantifying functions are based on Chapter 9 in Steven J. Luck's book [*An introduction to the event-related potential technique* (2014, MIT press)][1], with additional latency measures based on 
[Kiesel, Miller, Jolicœur & Brisson's 2008 paper: *Measurement of ERP latency differences: A comparison of single‐participant and jackknife‐based scoring methods*][2].

@[toc]

---

All tools require the following input (in this order):

1. Specific measure name.
2. ERPs structure where all the data is stored.
3. Conditions form which measures are wanted.
4. List of Electrodes for measurement.
5. Time Window of measurement.

For a complete list of required and optional input, see the `Help` section of these function.

## Measuring Amplitudes
All amplitude measures are taken using the `epp_getamplitude()` function.

| Tool | Description | Example |
| ------ | ----------- | --- |
| Peak | Measures the Amplitude at the most (positive or negative) Peak within a defined time-window. Can also be used to find local peaks. | `epp_getamplitude('peak',ERPs,conditions, electrodes,timeWindow,...`<br> `'direction',1,...` <br> `'local',1)`  |
| Mean | Measure the mean amplitude within a time-window | `epp_getamplitude('mean',ERPs,conditions, electrodes,timeWindow)` | 
| Integral | Measures the integral between the ERP wave, x-axis, and the time-window. | `epp_getamplitude('integral',ERPs,conditions, electrodes,timeWindow)` |
| Area  | Measures the (positive, negative or rectified) area relative to the x-axis within a time-window. | `epp_getamplitude('area',ERPs,conditions, electrodes,timeWindow,...`<br> `'direction',1)` | 

## Measuring Latencies
All latency measures are taken using the `epp_getlatency()` function, which also requires input of direction. 

| Tool | Description | Example |
| ------ | ----------- | --- |
| Peak | Measures the latency at the most (positive or negative) Peak within a defined time-window. Can also be used to find local peaks. | `epp_getlatency('peak',ERPs,conditions, electrodes,timeWindow ,direction,...`<br> `'local',1)`|
| Relative Criteriony <br> (aka Fractional Peak) | Latency is the first point before the peak that is % of peak amplitude | `epp_getlatency('relative_criterion',ERPs,conditions, electrodes,timeWindow ,direction,...`<br> `'local',1,...`<br>`'percentage',0.5)` |
| Baseline Deviation | Latency is the first point to be larger (smaller) than X standard deviations calculated on the baseline. |  `epp_getlatency('baseline_deviation',ERPs,conditions, electrodes,timeWindow ,direction,...`<br> `'criterion',-1)` |
| Absolute Criterion | Latency is the first point to be larger (smaller) than X mV (positive or negative). | `epp_getlatency('absolute_criterion',ERPs,conditions, electrodes,timeWindow ,direction,...`<br> `'criterion',-1)` |
| Fractional Area | Measure (positive, negative or rectified) area within a time-window, then find the point in time up to which area is xx% of the total area (default is 50%). | `epp_getlatency('fractional_area',ERPs,conditions, electrodes,timeWindow ,direction,...`<br> `'percentage',0.5,...` <br> `'boundary',0)` |

## Viewing Results
### Plotting Results
By adding the name-value pair `'plot', true` to any of the quantifying function, results will be plotted. This provides an easy way to gauge your parameters (did you choose the right time-window? electrodes? condition?).

For example:

![Plotting results][3]

### The Output Data
The results are saved into a structure variable consisting of two fields:
 - A table by the name of the measure type, with a row for each subject, and a column for each measurement taken (number of conditions * number of channels).
 - A structure containing all the input variables to the function.

---

## Notes
 - When averaging across electrodes (by adding the name-value pair `'average', true,`), this means that measures are made on the average of the selected electrodes (and NOT that the measurments of the selected electrodes are averaged).
 - When measuring using the Jackknife technique (by adding the name-value pair `'jackknife', true,`), don't forget to correct you F and t values by multiplying by (N-1)!
 - A `NaN` value is given when a true value cannot be calculated.


  [1]: https://mitpress.mit.edu/books/introduction-event-related-potential-technique
  [2]: http://onlinelibrary.wiley.com/doi/10.1111/j.1469-8986.2007.00618.x/full
  [3]: https://mfr.osf.io/export?url=https://osf.io/cjxn7/?action=download%26direct%26mode=render&initialWidth=848&childId=mfrIframe&format=1200x1200.jpeg