# Overview
Tasks allow you to perform CRUD operations against results.  This section will describe the different types of tasks provided, task views, task execution and grouping, as well as how to use saved restul filters and saved event filters to provide a more limited scope of results for your tasks. 

## Task Types
Scumblr ships with three task types:

* Sync
* Security
* Generic
* Maintenance
* Search (legacy)

### Sync Tasks
Sync tasks are used to create results via a variety of sources. Scumblr includes the following Sync tasks:

#### Github Sync
The Github sync task allows you to specify a Github organization (as well as its members) or a specific user and sync all of their repositories in to Scumblr.  If you have supplied an API key you can also use this to load private repositories as well.  

### Open Grok
The Open Grok sync task allows you to sync repositories indexed in your [Open Grok](https://opengrok.github.io/OpenGrok/) application.  

### Security Tasks
Security tasks are used to perform security checks or metadata collection against Results. 

#### Curl
The curl security task is the swiss army knife of Scumblr.  The curl task allows you to specify a curl command and grep the http response for certain strings, regular expressions, or http status codes.  

#### Github Analyzer
The github security task leverages the Github API to allow you to search for specific strings in files or paths.  This can be useful for monitoring for secrets, aws keys, rds instances, etc.  

#### Brakeman (Ruby on Rails Static Code Analyzer)
The Brakeman security task performs static code analysis against Ruby on Rails projects.  

#### Bandit (Python Static Code Analyzer)
The Bandit security task performs static code analysis against Python projects.  

### Generic Tasks
Generic tasks are used to perform non-specific tasks related to results. 

#### Sketchy
The Sketchy task is used to generate screenshots for Results.  This task calls the [Sketchy](https://github.com/netflix/sketchy) service (a separate application from Scumblr) and Sketchy asycronously calls back with a screenshot, text scrape, and dom capture of the Restult.  A status code is also captured which can be useful for Result Filters.  