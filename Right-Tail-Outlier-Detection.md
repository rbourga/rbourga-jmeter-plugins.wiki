# Introduction
This plugin acts as a "low-pass filter": it will parse the results of your test data and discard the samples at the top end so that when you use the "cleansed" data (i.e., without those upper outliers) for your statistical analysis, you will have a truer and more consistent picture of the application under test instead of your values being "skewed to the right" were you to use the original bulk results for your evaluation. The tool does not touch the samples at the lower end of the distribution.

![UpperOutlierRemoval](https://github.com/rbourga/rbourga-jmeter-plugins/blob/main/OutlierDetection/TukeyRightTailOutlierDetector/wiki/images/principle.jpg)

The reasons as to why some data points are much slower than others in a test are usually independent from the application under test and due to environmental issues such as ad-hoc network issues, jobs or tasks kicking off on the server under test in the middle of your test such as IIS Application Pool Recycles, Garbage Collection etc.

The plugin will find the upper bounds of the samples by itself using [Tukey's fences](https://en.wikipedia.org/wiki/Outlier#Tukey's_fences). It will save the trimmed results and the outliers in two separate files. You can then use the trimmed results file for your performance analysis; you may also review the list of outliers to check for any potential issues.

Finally, the upper bounds and the number of omitted samplers are displayed in a table which you can export should you wish to document the truncation process in your test report. In this table, when the number of samples that is left after the truncation is less than 100, the plugin will mark them as "Small Group" as a precaution.

## Recommendation
It is recommended to keep track of the samples that have been excluded from the results, e.g., across multiple tests, in order to determine if a pattern of concern is identified.

# Usage
## Via the GUI
### Adding the detector to a Test Plan
Add the plugin to a Test Plan via the "Add > Non-Test Elements" menu and then select "Upper Outlier Removal".

### Specify the input fields
* **Tukey constant k**:
chose between k = 1.5 if you want to be very severe and remove all outliers or k = 3 if you want to be less stringent and remove only the far out values. Default value is 3.
* **Filename**: JMeter results file you want to parse.

### Specify your pass/fail criteria
* **Removal Acceptable Limit**: maximum percentage of excluded outliers to pass (default is 20%).
There is no set number of outliers that can be unilaterally dismissed; adjust this threshold according to the Tukey k value that has been selected as well as to your testing environment. For example, by setting k = 1.5, you are using a high detection rate which may result with more than 20% of outliers.

Any samples where the percentage of samples that have been excluded exceed this criteria shall be marked as "failed" in the results table. A "failed" truncation means too many outliers were detected and that you should investigate the events to see if this is acceptable or not.

Press the Calculate button
The plugin parses the data and shows the results in a grid, together with their Apdex and CoV ratings. When the number of samples is less than 100, the plugin will mark them as "Small Group" as a precaution.

Save the calculation results in a CSV file
By clicking on the "Save" button, the plugin will copy the results into a csv file with a suffix of "_ApdexCoVScores.csv" to the input filename which you can then import into your final test report.

# See also
* [Lighthouse Variability](https://github.com/GoogleChrome/lighthouse/blob/main/docs/variability.md)