#ClientInvoker helps you to use the Wcf-Channel in the right way.

##Feature
* InvokeRequest do:
    * create Client
    * invoke Request
    * close/abort the Wcf-Channel
* Channel Events from System.ServiceModel.ICommunicationObject :
    * Opening
    * Opened
    * Closing
    * Closed
    * Faulted
* Authentifications
    * Basic
    * Windows
    * every other WCF-Authentification without InvokeRequest signature
* supports async/await pattern
* KIS (Keep It Simple)

##Known issues
- nothing known

##Example
Simple using with the default Example of Visualstudio.
```c#
            //Init Client
            //                             DataContract, ServiceClient
            var client1 = new ClientInvoker<IService1, Service1Client>();

            //invoke Request 
            var data = string.Empty;
            var result = client1.InvokeRequest(
                (clientBase) =>  // Lambda inject the ServiceClient
                {
                    //request some thing at the service
                    data = clientBase.GetData(1);

                    return !string.IsNullOrWhiteSpace(data);
                });

            // working result
            string demo1 = "Demo1() => " + nameof(result) + " -> " + result + 
                           " | " + nameof(data) + " -> " + data;
```

