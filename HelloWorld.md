# The Hello World application

## Creating the application

Create a new console application. Install [Json.Net](http://www.newtonsoft.com/json) for your project using NuGet. Chiro.CiviCrm.Wcf was built with Json.Net 6.0.7, but it also works with 6.0.8, and maybe later versions as well.

Your program must have access to Chiro.CiviCrm.Api.dll and Chiro.CiviCrm.BehaviourExtension.dll. The easiest way to do this, is to clone the repository (or download the released version), and add the source code of those two projects to your solution.

## Configure api access and WCF

Create a settings file for your project, and define the settings ApiKey and SiteKey. ApiKey must get the key from your API user, SiteKey is the site of the key CiviCRM instance.

Open 'App.Config', and add this WCF-configuration:

    <system.serviceModel>
      <extensions>
        <!-- The behavior extension for the CiviWebHttpBehavior -->
        <behaviorExtensions>
          <!-- In the line below, the part 'Version=1.0.0.0, Culture=neutral, PublicKeyToken=null' is NECESSARY -->
          <add name="CiviWebHttp" type="Chiro.CiviCrm.BehaviorExtension.CiviWebHttpBehaviorExtensionElement, Chiro.CiviCrm.BehaviorExtension, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null"/>
        </behaviorExtensions>
      </extensions>
  
      <behaviors>
        <!-- The endpoint behavior configuration for CiviCRM uses the CiviWebHttp behavior extension. -->
        <endpointBehaviors>
          <behavior name="CiviBehaviorConfiguration">
            <CiviWebHttp/>
          </behavior>
        </endpointBehaviors>
      </behaviors>
  
      <bindings>
        <!-- Use a custom content type mapper for the webHttpBinding. This is needed to use Newtonsoft.Json for deserializing the services responses. -->
        <webHttpBinding>
          <binding name="CiviBindingConfiguration" contentTypeMapper="Chiro.CiviCrm.BehaviorExtension.MyRawMapper, Chiro.CiviCrm.BehaviorExtension, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null">
            <security mode="Transport" />
            <!-- If your endpoint uses http instead of https, change the security
                 mode from "Transport" to "None".
                 DO NOT USE UNENCRYPTED HTTP TO CONNECT TO A PRODUCTION SERVER! -->
          </binding>
        </webHttpBinding>
      </bindings>
  
      <client>
        <!-- 
        Define the endpoint of your API below. You can name the endpoint, if you want to connect to different CiviCRM instances.
        Use the binding and behavior configurations defined above. The service contract is Chiro.CiviCrm.Api.ICiviCrmApi.
        -->
        <endpoint 
          address="https://192.168.124.1/dev2/sites/all/modules/civicrm/extern/rest.php" 
          binding="webHttpBinding" 
          bindingConfiguration="CiviBindingConfiguration" 
          behaviorConfiguration="CiviBehaviorConfiguration" 
          contract="Chiro.CiviCrm.Api.ICiviCrmApi"/>
      </client>
    </system.serviceModel>

You'll have to change the endpoint address according to the location of your CiviCRM instance.

## Hello world!

Once you've done all this, the program code below should run: (Make sure that a contact exists with the external ID you are looking for.)

    using System;
    using System.Diagnostics;
    using System.Linq;
    using System.ServiceModel;
    using Chiro.CiviCrm.Api;
    using Chiro.CiviCrm.Api.DataContracts.Entities;
    using Chiro.CiviCrm.Api.DataContracts.Requests;
    using Chiro.CiviSandbox.HelloWorld.Properties;
    
    namespace Chiro.CiviSandbox.HelloWorld
    {
        class Program
        {
            private static void Main(string[] args)
            {
                string apiKey = Settings.Default.ApiKey;
                string siteKey = Settings.Default.SiteKey;
    
                Contact contact;
    
                // This request will fetch the contacts with an external identifier
                // that equals 60155.
                var request = new ContactRequest
                {
                    ExternalIdentifier = "60115"
                };
    
                using (var channelFactory = new ChannelFactory<ICiviCrmApi>("*"))
                {
                    using (var client = channelFactory.CreateChannel())
                    {
                        // Call the service, and check whether the result is valid.
                        // You might want to use a wrapper class for this.
                        var result = client.ContactGet(apiKey, siteKey, request);
                        if (result.IsError != 0)
                        {
                            throw new ApplicationException(result.ErrorMessage);
                        }
    
                        // Doe iets met het resultaat.
    
                        Debug.Assert(result.Count == 1);
                        contact = result.Values.First();
                    }
                }
                Console.WriteLine("{0} {1}", contact.FirstName, contact.LastName);
    
                // A contact comes with (if available) 1 address, 1 e-mail address and 1 
                // phone number.
                Console.WriteLine("Address: {0}, {1} {2} - {3}", contact.StreetAddress, contact.PostalCode,
                    contact.City,
                    contact.Country);
                Console.WriteLine("E-mail: {0}", contact.Email);
                Console.WriteLine("Phone number: {0}", contact.Phone);
    
                Console.WriteLine("Press enter.");
                Console.ReadLine();
            }
        }
    }

## Increase the maximum API response size

If you want to retrieve a lot of data using the API (for example, information about 50 contacts), then you should add a `maxReceivedMessageSize` attribute to your binding in the config file. E.g. `maxReceivedMessageSize = "200000"`. By default, WCF will throw an exception if the response exceeds 65535 bytes.