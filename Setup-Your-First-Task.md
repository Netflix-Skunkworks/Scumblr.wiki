# Overview
After you have setup and configured Scumblr, let's walk through how you can setup your first task.  We use Tasks in Scumblr to perform search operations to create new results, analysis of result data (static, dynamic, etc.), and other administrative functions (removing old events/logs from Scumblr, etc.).  More information on tasks can be found on the [Tasks wikipage](http://github.com/Netflix/Scumblr2/wiki/tasks).  

## Create A Result
For this example, we'll run an analyzer task against an existing result within Scumblr.  Results can be crated a number of ways in Scumblr as described below.  For now, let's go ahead and create a result manually through the UI.

Click the "New Result" button found on the Results page.  Next fill out the form including the Url and Title (they should match and include the FQDN).  

![](http://i.imgur.com/U8y2uYu.png)

You should now see the Result you just created:

![](http://i.imgur.com/JSwTMTd.png)

## Registering A Task
Tasks can be used for a number of different functions in Scumblr.  For this example, we are going to leverage the [https://github.com/Netflix/Scumblr2/wiki/Curl-Analyzer](Curl Analyzer)

### Manual Results
Manual results can be created a number of different ways:

1.  Clicking the "New Result" button found on the Results page

![](http://i.imgur.com/eHZnNI2.png)

2.  Clicking the "Bulk Add Results" button and providing a new-line delimited list of FQDNs.  You can optionally Tag these results as well.  

![](http://i.imgur.com/LrWdam4.png)

3.  You can use the rails console to create results manually:

```bash
cd /path/scumblr
rails c
```

```ruby
res = Result.new(url: "https://www.netflix.com", title: "https://www.netflix.com", domain: "www.netflix.com")
res.save
```

### Search Results
