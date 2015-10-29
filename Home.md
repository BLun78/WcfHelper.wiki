#Welcome to the WcfHelper wiki!

##Introduction
###[[ConfigurationClientBase]]
With a [[ConfigurationClientBase]] you can develop your ClientProxy like a componet with included configuration. You can use the GlobalAssembly.config (web.config/*.exe.config), but although  you can use the Assembly.config (*.dll.config).
###[[ClientInvoker]]
The [[ClientInvoker]] helps you to Open, Close and Abort the clientchannel in the right way. It works for Sync and Async/Await pattern. 

##Feature
* [[ConfigurationClientBase]]
* [[ClientInvoker]] wich implement [[IClientInvoker]] 
* Mock: [[MockErrorClientInvoker]]
* Mock: [[OperationContextMock]]
* Mock: [[WebOperationContextMock]]

##License 
The MIT License (MIT) Copyright (c) 2015 Björn Lundström