# Requests and entities

civicrm.net supports these entities:

* Contact
* Event
* Membership
* Relationship
* Address
* Email
* Im
* Phone
* Website
* LocBlock

If you want to address the API, you send a request. Depending on the method you call, the result will be one entity or a result that contains zero or more entities.

A request class is significantly different from a result, mainly because of the way [Chaining](Chaining) and [Filtering](Filters) are implemented. Theoretically every entity should have a seperate entity request. For most entities this is OK, but some requests are still missing. I am accepting pull requests :-)

The requests are defined in [Chiro.CiviCrm.Api/DataContracts/Requests](https://github.com/johanv/civicrm.net/tree/master/Chiro.CiviCrm.Api/DataContracts/Requests). Entity classes are in [Chiro.CiviCrm.Api/DataContracts/Entities](https://github.com/johanv/civicrm.net/tree/master/Chiro.CiviCrm.Api/DataContracts/Entities). The entities that don't have a separate request class yet are in [Chiro.CiviCrm.Api/DataContracts/EntityRequests](https://github.com/johanv/civicrm.net/tree/master/Chiro.CiviCrm.Api/DataContracts/EntityRequests); this folder should be empty somewhere in the future.

To summarize: you send a request to the API, and the API returns an entity, or a result containing a list of entities. To find out what methods civicrm.net supports, take a look at [Chiro.CiviCrm.Api/ICiviCrmApi.cs](https://github.com/johanv/civicrm.net/blob/master/Chiro.CiviCrm.Api/ICiviCrmApi.cs).