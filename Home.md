#Welcome to the WcfHelper wiki!

##Introduction
In a SOA area you wouled have a lot of Micro-Services. Every service represent one client configuration. 
For this situation you need WcfHelper. The WcfHelper helps you with working with so much configurations. The idea is one ClientProxy is develop by one Assembly with one app.config as one component.

###Feature
* [[ConfigurationClientBase]]
* [[ClientInvoker]] wich implement [[IClientInvoker]] 
* Mock: [[MockErrorClientInvoker]]
* Mock: [[OperationContextMock]]
* Mock: [[WebOperationContextMock]]

##Demo
It is a [demo project](https://github.com/BLun78/WcfHelper/tree/master/src/Demo). I depends on [WcfHelper](https://github.com/BLun78/WcfHelper). It is an example how do you use WcfHelper.

###[[ConfigurationClientBase]]
With a [[ConfigurationClientBase]] you can develop your ClientProxy like a componet with included configuration. You can use the GlobalAssembly.config (web.config / \*.exe.config), but although  you can use the Assembly.config (\*.dll.config). The default for reading configuration is: read the Assembly.config and then make a fallback to the GlobalAssembly.config for looking a ClientEndpointConfiguration. 

###[[ClientInvoker]]
The [[ClientInvoker]] helps you to Open, Close and Abort the clientchannel in the right way. It works for Sync and Async/Await pattern. It provide the events: Opening, Opened, Closing, Closed and Faulted. The [[ClientInvoker]] is mockable because it inheritats [[IClientInvoker]].

###[[MockErrorClientInvoker]]
The [[MockErrorClientInvoker]] is a mock of [[IClientInvoker]]. You can harder your software with it. you can throw the events: Opening, Opened, Closing, Closed and Faulted. Can create your error and read the parameter input.

##Testing
All features are proved of unittests.

##Download
You can get it on [Nuget.org](https://www.nuget.org/) and [Symbolsource.org](http://www.symbolsource.org/).
* Nuget: [WcfHelper](https://www.nuget.org/packages/Blun.WcfHelper) und  [WcfHelper.Mock](https://www.nuget.org/packages/Blun.WcfHelper.Mock)
* Symbolsource.org: [Symbolsource.org](http://www.symbolsource.org/)

##to my person
I am an It-Consultant for .NET. I'm working now in SOA-Projekts. 
I write Software over 17 years and my name is [Björn Lundström](https://github.com/BLun78) (Bjoern Lundstroem).

##License 
The MIT License (MIT) Copyright (c) 2015 Björn Lundström