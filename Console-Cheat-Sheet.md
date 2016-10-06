# Overview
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
