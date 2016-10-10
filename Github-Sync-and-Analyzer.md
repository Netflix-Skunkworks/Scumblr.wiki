In order to use the Github search or Github sync tasks you'll need to get a Github OAuth token. To do this, follow the directions on [[this page|https://help.github.com/articles/creating-an-access-token-for-command-line-use/]].

In your Scumblr initializer configure the API OAuth token as follows:
    
    config.github_oauth_token        = '<Github OAuth token>'

Note: You will need to restart Scumblr in order for the config change to be picked up.