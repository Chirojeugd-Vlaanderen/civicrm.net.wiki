# The HTTP requests

If you look at [Chiro.CiviCrm.Api/ICiviCrmApi.cs](https://github.com/johanv/civicrm.net/blob/master/Chiro.CiviCrm.Api/ICiviCrmApi.cs), you can see more or less how civicrm.net sends a request to the CiviCRM API: the keys and the request are just part of the request URL.

From a security perspective this is a bad idea. Because this way you can extract - among other things - the API keys from the log files on the server. I would have preferred to pass those keys passed as POST information, but that was not obvious to do with WCF. For an HTTP API, WCF expects only one object in the POST data, containing all information in its properties. We could customize WCF to work around this. This would be a good thing, but it won't be trivial. So for now it is just an open issue (#46).

But for the time being, it makes debugging simple. If you look into the server logs, you can just copy the requests to curl. For example:

    curl -X POST 'https://server.example.org/some-line-form-the-server-log'