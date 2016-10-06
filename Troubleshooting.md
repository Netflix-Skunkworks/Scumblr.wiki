Table of Contents
=================
* [Overview](Troubleshooting.md#overview)
  * [Common Issues](Troubleshooting.md#common-issues)
    * [Task Doesn't Seem To Execute](Troubleshooting.md#task-doesnt-seem-to-execute)
    * [Individual Results or Task Views Seem to be Missing Data or Partials](Troubleshooting.md#individual-results-or-task-views-seem-to-be-missing-data-or-partials)
    * [My Saved Result Filters Are Not Updating Columns](Troubleshooting.md#my-saved-result-filters-are-not-updating-columns)
  * [Console Cheat Sheet](Troubleshooting.md#console-cheat-sheet)
    * [Results](Troubleshooting.md#results)
      * [Retrieve Result Metadata](Troubleshooting.md#retrieve-result-metadata)
    * [Tasks](Troubleshooting.md#tasks)
      * [Retrieve Task Events](Troubleshooting.md#retrieve-task-events)
      * [Execute a Task](Troubleshooting.md#execute-a-task)

# Overview
This page describes some common issues you may run into when using Scumblr.  

## Common Issues

### Task Doesn't Seem To Execute
* Check that sidekiq is running
* Try executing the Task via the command line
* Navigate to `/events` and look for the Run event type for your specific Task

### Individual Results or Task Views Seem to be Missing Data or Partials
* Check the Result or Task event pages for errors, which may indicate a bug with a partial
* You can load a result or task's metadata by typing either `/results/<id>/get_metadata.json` or `/tasks/<id>/get_metadata.json`

### My Saved Result Filters Are Not Updating Columns
* Make sure you are checking the `Save Columns?` toggle on the edit page for your Saved Filter

## Console Cheat Sheet
This is a quick reference guide of command line cheats that may help you with troubleshooting issues with Scumblr.

To load the console, simply cd to your Scumblr root folder and run:

```ruby
rails c
```

### Results

```ruby
> res = Result.where(id: <id>).first
```

#### Retrieve Result Metadata

```
> res.metadata
```

### Tasks

```ruby
> task = Task.where(id: <id>).first
```

#### Retrieve Task Events

```ruby
> task.events
```

#### Execute a Task

```ruby
> task.perform_task
```
