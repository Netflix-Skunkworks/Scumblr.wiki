##Overview
Result filtering allows you to narrow down and focus your efforts on the results you care about.  

## Basic Filtering
For all text boxes, Scumblr will perform a like match (so you don't need to provide an absolute value).  The only exception is `Metadata`, which we will discuss later.  

For drop down boxes that have multi-select, the search filter will use an `AND` operator when performing the search.  

For reference, navigate to your Scumblr's Results page.  Let's walk through what all the different filter options mean:

### URL
Will match for a Result's URL.  

### URL Does Not Contain
Will remove any results that match this URL. 

### Title
Will match for a Result's Title.  

### Title Does Not Contain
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
Scumblr tasks can store additional metadata within a Result.  The metadata object in results in a hash that is stored within a jsonb column which allows for flexible searching.  

### What Metadata is Available?
If You are unsure on how to use the metadata object for your search, it is helpful to observe the metadata for a particular result.  You can retrieve a Result's metadata by simply appending `/get_metadata.json` to the end of your Result ID (see example below):

`https://www.your_scumblr.com/Result/12234/get_metadata.json`

Here's a screenshot of our Result we used during the Getting Started guide:

![](http://i.imgur.com/T66SY5N.png)

### Metadata Quick Reference

`{vulnerabilities: [{some_key: bar, ...}}` - To search for if a metadata key is present, you can just search for the `key name`

```
vulnerabilities
```

`{some_item: {some_key: bar, ...}}` -  To search for a hash within a hash, you can use the `:` delimiter 

```
some_item:some_key
```

`vulnerability_count: {low: 1}` - To search for a numerical value you can use the >=, >, <=, < == != booleans

```
vulnerability_count:low>=1
```

You can also search for the absence of a key such as:

```
!vulnerabilities
```

`{some_key: {nested_key: ["element1","element2","element3"]}}`
To search for an element in an array, you can use the jsonb operator @>

```
some_key:nested_key@>["element1"]
```





Let's walk through how we may perform some searches using the data represented here.  It should be noted that to fully demonstrate the power of this search it's important to have a variety of security tasks configured and results to perform security operations against.  

For each example below, you should be able to paste the code into your Metadata text field and perform the search. 



### Show me results with Vulnerabilities

`Vulnerabilities`




## 