# civicrm.net

This project enables access to the CiviCRM API from a .NET application through [Windows Communciation Foundation](https://msdn.microsoft.com/en-us/library/ms731082%28v=vs.110%29.aspx).

It should work with CiviCRM 4.7 or later. You could run it on CiviCRM 4.5 and 4.6, but then you'll probably need to patch your CiviCRM instance. You can contact https://github.com/johanv for more info about that.

## Getting started

* [The hello world application](HelloWorld)
* [Requests and entities](RequestsAndEntities)

## Technical information

* [About the HTTP requests](HttpRequests)
* [API Explorer: Direct access to the API](ApiExplorer)
* [API user permissions](Permissions)

## Advanced usage

* [Usage of limit, offset and sort](Options)
* [Chaining: Multiple requests in one call](Chaining)
* [Filtering the results](Filters)
* [Control which information is returned](ReturnFields)
* [Ways to handle custom fields](CustomFields)

## Examples

* Contacts with a relationship to another contact at a certain time
* Events that are happening right now, including adress
* Contacts with a relationship to another contact with information about the events they attended

## Issues

* [GetSingle when no results are found](GetSingleNotFound)
