# The Hello World application

Create a new console application. Install [Json.Net](http://www.newtonsoft.com/json) for your project using NuGet. Chiro.CiviCrm.Wcf was built with Json.Net 6.0.7, but it also works with 6.0.8, and maybe later versions as well.

Your program must have access to Chiro.CiviCrm.Api.dll and Chiro.CiviCrm.BehaviourExtension.dll. The easiest way to do this, is to clone the repository (or download the released version), and add the source code of those two projects to your solution.

My examples use a little library called ServiceHelper, that calls a generic WCF service if the service contract and the WCF configuration are present. There are probably better and more efficient ways to call the service, but I leave it to you to find your preferred way.

You can clone the source code for ServiceHelper from http://websites.chiro.be/servicehelper-git.git. This library is nothing special, as you will see when you browse the source code. Some more information (in Dutch) is available on the [projects website](https://develop.chiro.be:3000/projects/servicehelper).

**(work in progress)**