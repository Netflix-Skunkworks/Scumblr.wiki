In order to search eBay, you'll need to get an App ID following the instructions laid out [[here|http://developer.ebay.com/DevZone/guides/ebayfeatures/Basics/Call-DevelopmentKeys.html]]. 

Once you have setup your account and generated production keys. Add the **APP_ID** to your scumblr initializer config file. Example:

`config.ebay_access_key = "<APP_ID>"`

**Note: You will need to restart Scumblr in order for the config change to be picked up.**