# Limit, offset and sort

Suppose you call the API this way:

            var result =
                serviceHelper.CallService<ICiviCrmApi, ApiResultValues<Contact>>(
                    svc => svc.ContactGet(apiKey, siteKey, new ContactRequest { ContactType = ContactType.Organization } ));

The API won't return all organizations at once; it will cut off the list after the 25'th item. If you want more objects, you can use the `limit` option. For example:

            var request = new ContactRequest
            {
                ContactType = ContactType.Organization,
                ApiOptions = new ApiOptions
                {
                    Limit = 50,
                    Offset = 200,
                    Sort = "external_identifier DESC"
                }
            };

            var result =
                client.ContactGet(apiKey, siteKey, request);

This request will sort the organizations backwards on external identifier, it will ignore 200 results, and return the next 50.

## CiviCRM column names

You might have noticed that the column name `external_identifier` uses the 'CiviCRM notation' (lower case and underscores), and not the CamelCase property names of the entity classes (see #19). Especially if you use [Custom Fields](CustomFields) this can be difficult. If you're not sure about the CiviCRM column name of some property, you can check this in [Chiro.CiviCrm.Api/DataContracts/Entities](https://github.com/johanv/civicrm.net/tree/master/Chiro.CiviCrm.Api/DataContracts/Entities).
