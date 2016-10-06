# Overview
Results are objects used to perform operations against (which may include indexing, security tasks, enrichment of data, etc.).  A result simply needs to define the following:

* URL
* Title
* Domain

## Creating Results
Results can be crated via sync tasks, search tasks or manually.  More details on creating results with tasks can be found in the [Tasks](https://github.com/Netflix/Scumblr2/wiki/Tasks) page.  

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

## List Results
You can navigate to `/results` to get a list of Results.  

![](http://i.imgur.com/A405i52.png)

You can click the drop down arrow on the left of the Result list to expand all Result details or click individual arrows to expand result details on a single result.  You can also click the Show button to navigate to the individual result and view additional details including result events.  

## Actions on Listed Results
You can select a checkbox on any result and the Actions associated with that result will load.  This includes the ability to assign a status to a result, add or remove result Tags (which you can use for easier searching) or assigning a particular Scumblr user to the restul.  

If you select the "Update" button you can force generation of screenshots, so if you have setup integration into Sketchy, all results selected will be updated with new screenshots.  

![](http://i.imgur.com/8EjYzG4.png)

You can also delete results using the Actions page.  

### Customize Columns
Columns are customizable.  If you select the gear widget in the top of the Results page you can customize the list view.  Built-in Fields are auto-filled while Metadata is a free form text field where you can customize which metadata attributes you'd like to list in this view.

![](http://i.imgur.com/Teof0D7.png)

### Tile View
Clicking the Tile button will render the view such that you can see the screenshots captured for results.  

![](http://i.imgur.com/C1WH6vP.png?1)

![](http://i.imgur.com/mZ9eXif.png)

To go back to List view, click the list button:

![](http://i.imgur.com/PbyL50H.png)

### List a Specific Result

You can list a specific result by clicking the Show button:

![](http://i.imgur.com/m8ObaKt.png)