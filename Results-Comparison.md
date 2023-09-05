# Introduction
This plugin measures the difference between the averages of two test runs using [Cohen's d effect size](https://en.wikipedia.org/wiki/Effect_size#Cohen's_d). It quantifies the magnitude of the difference by using Sawilowsky's rule of thumb. In order to help you make a call between the two runs, the plugin also displays the Coefficent of Variation and the Error rate of the two results being compared.

The plugin lets you specifiy a maximum acceptable threshold for Cohen's d that will be used for a pass/fail test. Finally, it presents the results of the analysis in a table that you can import into your test report.

## Description of magnitudes for d
The following table describes the possible actions that you can take given the computed value of Cohen's d between the Variation and Control versions of your application:

![Cohen's d table actions](https://github.com/rbourga/rbourga-jmeter-plugins/blob/main/ResultsComparison/CohenDEffectSize/wiki_images/cohensd_table.PNG)
