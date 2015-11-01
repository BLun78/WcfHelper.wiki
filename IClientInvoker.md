#IClientInvoker\<TChannel, TClientBase\> for IoC, DI and Mocking

##Feature
* designe for IoC, DI and Mocking

##Example for IoC/DI
```c#
    using WcfHelper;
    using WcfHelper.Mock;

    class Program
    {
        // IoC/DI Container 
        private static Container container = new Container();

        static void Main(string[] args)
        {
            var resultData = string.Empty;


            // Register Container
            Register();

            // resolve DI
            IClientInvoker<IService1, Service1Client> client
                = container.GetInstance<IClientInvoker<IService1, Service1Client>>();

            //invoke Request
            bool requestResult = client.InvokeRequest(
                                    (clientBase) =>
                                        {
                                            //do service request
                                            resultData = clientBase.GetData(666);

                                            return !string.IsNullOrWhiteSpace(resultData);
                                        });
                
            Console.WriteLine(requestResult);
        }

        public static void Register()
        {
            container.Register<IClientInvoker<IService1, Service1Client>,
                               ClientInvoker<IService1, Service1Client>>();

            container.Register<IClientInvoker<IService2, Service2Client>,
                               MockErrorClientInvoker<IService2, Service2Client>>();
        }
    }
```

