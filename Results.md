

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
