# Configuration

Several components of Scumblr require configuration, which can be done using an initializer file. A sample is included in the repo under config/scumblr.rb.sample. This page will discuss the settings that can be configured using this file.

**Note: To set these settings using environment variables, use the initializer to specify the environment variable in use for each setting. Example:**

`config.sketchy_verify_ssl = ENV["SKETCHY_VERIFY_SSL"]`

This will use the "SKETCHY_VERIFY_SSL" environment variable for this configuration setting.

## Search Provider Configuration

Many search providers will need to be configured (i.e. providing access tokens, API keys, etc.) in order to work properly. For the built-in providers please see the pages below for details on their settings/configuration:

* [[eBay|eBay-Search-Provider-Configuration]]
* Facebook (Coming soon)
* [[Google|Google Search Provider Configuration]]
* [[Twitter|Twitter-Search-Provider-Configuration]]
* Youtube (Coming soon)


## Sketchy