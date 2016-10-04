##Overview
Result filtering allows you to narrow down and focus your efforts on the results you care about.  

## Basic Filtering
For all text boxes, Scumblr will perform a like match (so you don't need to provide an absolute value).  The only exception is `Metadata`, which we will discuss later.  

For drop down boxes that have multi-select, the search filter will use an `AND` operator when performing the search.  

For reference, navigate to your Scumblr's Results page.  Let's walk through what all the different filter options mean:

### URL
Will match for a Result's URL.  

### URL Does Not Containt
Will remove any results that match this URL. 

### Title
Will match for a Result's Title.  

### Title Does Not Containt
Will remove any results that match this Title. 

### Tags
Multi-Select dropdown of Tags you can use to filter results.

Tags can be used to do logical grouping of your results.  Many tasks allow you to Tag a result when it is identified.  You can manually add Tags to results in the Result view page.  You can also assign multiple results to the same Tag by using the Actions dropdown when selecting results.  

### Assignee
Multi-Select dropdown of Assignees you can use to filter results.

You can assign a user to a particular result in the Result view page.  You can also assign multiple results to the same Assignee by using the Actions dropdown when selecting results.  

### Status
Multi-Select dropdown of preconfigured statues you can use to filter results.  

The Status filter only works if you have already set up statues for your Scumblr.  

### Task (Search)
Multi-Select dropdown of tasks you can use to filter on results that were created by the task. 

This filter does not work on results updated by a task.  

### Event Filter
Multi-Select dropdown of event filters you can use to filter on results.  

### Metadata
multi-input text box to allow advanced searching of metadata.  More on this later.  

### Workflow Flag
Multi-Select dropdown of workflow flags you can use to filter on results.  This requires you to have configured [Workflowable](https://github.com/Netflix/Workflowable) and defined a number of Workflow flags.  

### Workflow Stage
Multi-Select dropdown of workflow stages you can use to filter on results.  This requires you to have configured [Workflowable](https://github.com/Netflix/Workflowable) and defined a number of Workflow flags.  

### Include closed?
Toggle to include results that have a status which includes the `closed` field.  

## Advanced Filtering with Metadata

## 