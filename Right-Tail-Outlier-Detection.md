# Introduction
This plugin acts as a "low-pass filter": it will parse the results of your test data and discard the samples at the top end so that when you use the "cleansed" data (i.e., without those upper outliers) for your statistical analysis, you will have a truer and more consistent picture of the application under test instead of your values being "skewed to the right" were you to use the original bulk results for your evaluation. The tool does not touch the samples at the lower end of the distribution.

![UpperOutlierRemoval](https://github.com/rbourga/rbourga-jmeter-plugins/blob/main/OutlierDetection/TukeyRightTailOutlierDetector/wiki/images/principle.jpg)

The reasons as to why some data points are much slower than others in a test are usually independent from the application under test and due to environmental issues such as ad-hoc network issues, jobs or tasks kicking off on the server under test in the middle of your test such as IIS Application Pool Recycles, Garbage Collection etc.

The plugin will find the upper bounds of the samples by itself using [Tukey's fences](https://en.wikipedia.org/wiki/Outlier#Tukey's_fences) and provides you with two options for the Tukey k parameter: you can either be very severe and remove all outliers by selecting k = 1.5, or be less stringent and remove only the far out values with k = 3.
It will save the trimmed results and the outliers in two separate files. You can then use the trimmed results file for your performance analysis; you may also review the list of outliers to check for any potential issues.

Finally, the upper bounds and the number of omitted samplers are displayed in a table which you can export should you wish to document the truncation process in your test report. In this table, when the number of samples that is left after the truncation is less than 100, the plugin will mark them as "Small Group" as a precaution.

## Recommendation
It is recommended to keep track of the samples that have been excluded from the results, e.g., across multiple tests, in order to determine if a pattern of concern is identified.

# See also
* [Lighthouse Variability](https://github.com/GoogleChrome/lighthouse/blob/main/docs/variability.md)