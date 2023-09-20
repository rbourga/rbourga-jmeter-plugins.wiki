# Introduction
This plugin acts as a "low-pass filter": it will parse the results of your test and discard the data at the top end so that when you use the "cleansed" data (i.e., without those upper outliers) for your statistical analysis, you will have a truer and more consistent picture of the application under test instead of your values being "skewed to the right" were you to use the original bulk results. The tool does not touch the samplers at the lower end of the distribution.

![UpperOutlierRemoval](https://github.com/rbourga/rbourga-jmeter-plugins/blob/main/OutlierDetection/TukeyRightTailOutlierDetector/wiki/images/principle.jpg)

The reasons as to why some data points are much slower than others in a test are usually independent from the application under test and due to environmental issues such as ad-hoc network issues, jobs or tasks kicking off on the server under test in the middle of your test such as IIS Application Pool Recycles, Garbage Collection etc.

# See also
* [Lighthouse Variability](https://github.com/GoogleChrome/lighthouse/blob/main/docs/variability.md)