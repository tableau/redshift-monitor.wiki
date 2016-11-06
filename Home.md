#Welcome to the redshift-monitor wiki!


## Overview

redshift-monitor is simple project which: 

* Uses an AWS Lambda function to gather key performance metrics from your Redshift cluster on a regular basis
* Permanently stores these metrics in an RDS PostgreSQL instance
* Includes a sample Tableau workbook which allows you to explore and visualize metrics

Metrics are captured via individual queries executed by the Lambda function. Some metics are captured hourly, some daily. You can modify frequency of data capture by modifying the Lambda function's schedule and/or the source code itself. 

The queries in question focus on performance measures identified by the Redshift team as "important to performance" throughout their documentation, blog posts, and presentations on Redshift performance.

You may (and hopefully will) modify the source code of the function and add additional queries. You will also need to manually update the design of the RDS table to accommodate new metrics. 
 
## About the sample workbook

[Redshift Monitor.twb](https://github.com/tableau/redshift-monitor/releases) is a sample workbook which demonstrates how you _might_ consume the data you have stored. It is not designed to be all things to all people, however. The visualizations found in the workbook are part of a story, and you may or may not find the story format useful on a day-to-day basis. You should modify and make this sample your own vs. attempting to use as-is.

When exploring the workbook, you will note: 

* The sample data it contains is limited, and not real-world
* The sample data contains wild variations in query execution counts and elapsed time as the test cluster was resized on a regular basis. There will be days when everything is "slow", days when everything is "fast", and days when nothing happens at all. Don't worry, you're not crazy.
* In some cases, a dashboard will be designed to highlight specific configuration details of the cluster. For example, there are two WLM queues defined in the sample cluster that was used for data collection. If you do not use WLM queues, you may wish to ignore the associated samples. If you have more than two WLM queues, you will need to modify the dashboard(s) to accommodate them.  

![Metric by Time](https://cloud.githubusercontent.com/assets/4821360/19917851/ca7ea7c0-a101-11e6-89ea-71bfb4e4a1d1.png)

In the viz above, you can monitor the count of performance alerts, queries, transactions, or ungranted locks by time. 

A similar, yet simplified version of the previous dashboard monitors hourly average query execution time: 

![Elapsed Query Execution Time by Hour](https://cloud.githubusercontent.com/assets/4821360/19918487/9ddc7f12-a106-11e6-9dbd-a37fafda28a8.png)

It's also important to understand whether your queries are queueing *in* your WLM queue. The viz below helps you with this: 

![WLM Wait Time](https://cloud.githubusercontent.com/assets/4821360/19919057/3bab3cd4-a10b-11e6-86de-2ebbbf94b36b.png)

As you can see, the "All Others - High RAM" queue is experiencing some wait time.

The dashboard below tracks either average query time, max query time, or query count by time for multiple WLM queues. Note that average query execution time is lower on the "fast" queue. This dashboard must be hand-modified as you add (or subtract) query queues in Redshift. 

![Metrics by queue](https://cloud.githubusercontent.com/assets/4821360/19918557/39c18fee-a107-11e6-8de9-64d88fbe28ac.png)

The dashboard below displays the fifty longest running queries over the last 7 days as captured on EACH day of the month (therefore, there will likely be more than 50 entries). Note that if the query has been executed multiple times, you can see average and maximum execution time: 

![Expensive Queries](https://cloud.githubusercontent.com/assets/4821360/19918683/566f6b74-a108-11e6-97f5-92ecbc846085.png)

Skew is evil, and you want keep an eye out for it. Tables which have a distribution key **should** have a low Skew Ratio (below 15%? I'm not sure of the exact number) and Slice Population %. Tables distributed EVENly will have an 100% Slice Population. Tables with a dist style of ALL may NOT hit 100% Slice Population, but I think that's OK. 

![Skew is bad](https://cloud.githubusercontent.com/assets/4821360/19918990/d0bbfabc-a10a-11e6-9309-7fbc4b669412.png)

Redshift is kind enough to alert you to performance problems, so shouldn't you pay attention? This viz makes the process easier, detailing the number and type of performance alerts Redshift throws: 

![Perf Alerts](https://cloud.githubusercontent.com/assets/4821360/19919057/3bab3cd4-a10b-11e6-86de-2ebbbf94b36b.png)

Queries which spill to disk may negatively impact performance. Track those puppies with the following viz:

![SpillToDisk](https://cloud.githubusercontent.com/assets/4821360/19919244/6a8a52d2-a10c-11e6-8346-5ee55b62879a.png)

In the viz below, you can see how your users are filtering their queries. The dashboard allows you to see a count of how many times each filter was used OR the amount of time it took to apply the filter itself. The data is organized on a per-database-table basis. 

Use this information to make sure you have proper sort keys and distribution style in place based on where the "filter action" is: 

![Filters](https://cloud.githubusercontent.com/assets/4821360/19919352/263db33e-a10d-11e6-8e2a-dc7ba1e99cda.png)

##About the Sample Data Source

redshift-monitor includes a data source which maps directly to the redshift-data database you created on RDS. 

Each measure and dimension is self-documenting. Just hover over the measure or dimension to see what it does: 

<img width="300" alt="Self-documenting" src="https://cloud.githubusercontent.com/assets/4821360/19924211/ee7f7b80-a125-11e6-90e9-9ac35da3911d.png">

Both measures and dimensions are grouped into specific folders by function. In the screenshot below, several folders appear in _both_ the Measures and Dimensions pane. This is normal, as you may need related dimension and measures to interrogate certain types of Redshift performance information.  

<img width="300" alt="Data Pane" src="https://cloud.githubusercontent.com/assets/4821360/19923868/66baccc8-a124-11e6-9aab-b36f51c95351.png">

Data is generally grouped in one of three ways: 

**Current**: A moment-in-time reading of a metric. These metrics and associated dimensions occasionally have their place in an analysis, but aren't overly useful. 

**Last Hour**: These metrics are captured (by default) once an hour (24 times each day). They aggregate (count, average, min, or max) the metric across the hour in question. Example: 

<img width="357" alt="screen shot 2016-11-02 at 6 07 40 pm" src="https://cloud.githubusercontent.com/assets/4821360/19924542/58a41f24-a127-11e6-9a1a-1d8a39a7e3bc.png">

_The Last Hour Queries Spilled to Disk Count_ measure counts the number of queries which spilled to disk over the past 60 minutes. _The Last Hour Queries Spilled to Disk Count by Queue_ does the same thing, but is modified by WLM queue. In order to use "by Queue" measures, you should also leverage the _WLM Queue ID_ dimension.

**Last Seven Days**: "Last Seven Days" metrics capture and aggregate interesting information going back 7 days from the moment the information is collected. By default, the redshift-monitor collects these values once a day. 

NOTE: When in doubt, check out the source code: you'll be able to see very clearly that each of the fields above is associated with a query fired against Redshift. You'll also be able to see how often each query is executed. 

## Other Resources

Tableau and AWS have created a substantial body of knowledge that you can leverage to be successful. We consider the list below "must-read" material: 

[(White Paper) Tuning your Amazon Redshift and Tableau Software Deployment for Better Performance](https://www.tableau.com/learn/whitepapers/tuning-your-amazon-redshift-and-tableau-software-deployment-better-performance)

[Top 10 Performance Tuning Techniques for Amazon Redshift](https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-techniques-for-amazon-redshift/)

[AWS Redshift Developer Guide: Tuning Query Performance](http://docs.aws.amazon.com/redshift/latest/dg/c-optimizing-query-performance.html)

[AWS Redshift Developer Guide: Tutorial - Tuning Table Design](http://docs.aws.amazon.com/redshift/latest/dg/tutorial-tuning-tables.html)

[AWS Redshift Developer Guide: Tutorial - Configuring Workload Management (WLM) Queues to Improve Query Processing](http://docs.aws.amazon.com/redshift/latest/dg/tutorial-configuring-workload-management.html)










