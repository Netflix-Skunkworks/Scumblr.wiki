Table of Contents
=================  
* [Configuration](Configuration.md#configuration)
    * [Search Provider Configuration](Configuration.md#search-provider-configuration)
    * [Sketchy](Configuration.md#sketchy)

# Configuration

Several components of Scumblr require configuration, which can be done using an initializer file. A sample is included in the repo under config/scumblr.rb.sample. This page will discuss the settings that can be configured using this file. 

**Important Notes**

1. When using/editing the scumblr.rb.sample file to remove the "#" characters at the beginning of lines you want to use for configuration. The "#" symbol indicates a comment line, and scumblr will not pick up these configurations if the "#" symbol is not removed.

2. Configuration changes (such as adding/updating API keys) require Scumblr and Sidekiq to be restarted to pick up the configuration changes.

3. To set these settings using environment variables, use the initializer to specify the environment variable in use for each setting. Example:

`config.sketchy_verify_ssl = ENV["SKETCHY_VERIFY_SSL"]`

This will use the "SKETCHY_VERIFY_SSL" environment variable for this configuration setting.

## Search Provider Configuration

Many search providers will need to be configured (i.e. providing access tokens, API keys, etc.) in order to work properly. For the built-in providers please see the pages below for details on their settings/configuration:

* [[eBay|eBay-Search-Provider-Configuration]]
* [[Facebook|Facebook-Search-Provider-Configuration]]
* [[Google|Google Search Provider Configuration]]
* [[Twitter|Twitter-Search-Provider-Configuration]]
* [[Youtube|Youtube-Search-Provider-Configuration]]

## Security Task Configuration

* [[Github Analyzer|Github-Sync-and-Analyzer]]
* [[Brakeman|Brakeman-Analyzer]]
* [[Bandit|Bandit-Analyzer]]
* [[OpenGrok|OpenGrok-Analyzer]]

## Sync Task Configuration

* [[Github Sync|Github-Sync-and-Analyzer]]

## Sketchy