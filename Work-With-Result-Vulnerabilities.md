# Overview
This section of the GEtting Started guide will get you comfortable working with Vulnerabilities.  This portion assumes you have already gone through the rest of the Getting Started tasks including setting up a security task.  

## What are Vulnerabilities?
In the context of Scumblr, a vulnerablity is a finding associated with a result that can be flagged either `Observational` (meaning it may not be a vulnerablity in itself) or `Critical`, `High`, `Medium`, `Low`, `Informational`.  

## Working with a Vulnerability
Earlier in this tutorial, we stepped through setting up a Curl security task to identify if the server is running Apache.  For this tutorial, let's assume that upon further investigation this issue is more of a `low` risk finding instead of `observational`.  Let's go ahead and make some changes to this vulnerability to reflect this.

Let's go ahead and run our Saved Filter from the previous tutorial.  Click on the result (exp. www.scottbehrens.com) and expand out the Observation.  

![](http://i.imgur.com/EDE87bU.png)

In the upper left corner of the finding, we can change it's status.  Let's go ahead and update it to `Low`.  

![](http://i.imgur.com/7aZiNo2.png)

## Marking a Finding as Remediated
For this example, let's pretend we have removed the server banner and the issue is now resolved.  Many security analyzers (Github and Curl for example) will automatically detect when a vulnerablity is no longer present and flag the result as `Auto-Remediated`. 

Since this is just an example, let's go ahead and update the status to remediated.  You can do that by selecting the dropdown on the right of the vulnerability.  

![](http://i.imgur.com/Zogp4bf.png)

If you refresh the page you will see the vulnerability is no longer listed.  

### Vulnerability Filters
Vulnerability filters are a powerful tool to let you narrow down and filter out vulnerabilities.  As you saw earlier, we updated our vulnerablity to be a `low` risk finding and we also flagged it as remediated.  To show this remediated vulnerablity, you can filter based on the status `Remediated` as seen below:

![](http://i.imgur.com/WFyQpui.png)

### Dealing with Regressions
To simulate a regression, let's go ahead and re-run our Curl task.  Navigate to your Tasks page by clicking the link in the top banner.  Select the checkbox next to the Curl Analyzer and click the Run button.  

![](http://i.imgur.com/jZpQzCd.png)

Navigate back to your Result and you should see the vulnerability is now `reopened`.  

![](http://i.imgur.com/WFyQpui.png)