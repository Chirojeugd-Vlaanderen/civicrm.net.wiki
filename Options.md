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

## Example program

    using System;
    using System.Collections;
    using System.Collections.Generic;
    using System.ServiceModel;
    using Chiro.CiviCrm.Api;
    using Chiro.CiviCrm.Api.DataContracts;
    using Chiro.CiviCrm.Api.DataContracts.Entities;
    using Chiro.CiviCrm.Api.DataContracts.Requests;
    using Chiro.CiviSandbox.Options.Properties;
    
    namespace Chiro.CiviSandbox.Options
    {
        class Program
        {
            static void Main(string[] args)
            {
                string apiKey = Settings.Default.ApiKey;
                string siteKey = Settings.Default.SiteKey;
    
                IEnumerable<Contact> contactList;
    
                // Get all contacts, sort by external identifier (descending, just
                // for the sake of the example), ignore the first 10 results, and
                // get the next 5.
                // The sort property of ApiOptions expect the CiviCRM-name of the
                // fields, instead of the camel case name in civicrm.net.
                // https://github.com/johanv/civicrm.net/issues/19
                var request = new ContactRequest
                {
                    ContactType = ContactType.Organization,
                    ApiOptions = new ApiOptions
                    {
                        Limit = 5,
                        Offset = 10,
                        Sort = "external_identifier DESC"
                    }
                };
    
                using (var channelFactory = new ChannelFactory<ICiviCrmApi>("*"))
                {
                    using (var client = channelFactory.CreateChannel())
                    {
    
                        var result = client.ContactGet(apiKey, siteKey, request);
                        if (result.IsError != 0)
                        {
                            throw new ApplicationException(result.ErrorMessage);
                        }
                        contactList = result.Values;
                    }
                }
    
                foreach (var c in contactList)
                {
                    // The name of an organization is in  'OrganizationName'.
                    Console.WriteLine("{0} {1} {2}", c.ExternalIdentifier, c.OrganizationName, c.City);
                }
    
                Console.WriteLine("Press enter.");
                Console.ReadLine();
    
            }
        }
    }