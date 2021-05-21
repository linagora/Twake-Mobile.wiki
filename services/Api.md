## Services: API
This service is main entry point for communicating with Twake API. 
The **ApiService** class is implemented as a Singleton and like many other singletons can be accessed via _instance_ static property. 

The service is relatively simple, and acts as a very thin wrapper around Dio instance, which acts as HTTP client. The only somewhat complex logic handled by this service is done via Dio interceptors:
1. It intercepts each request and completes the endpoint path with current host (accessed through [[Globals]] instance). After that it checks whether there's a need to add the authentication token to headers of the request, and adds one if necessary.
2. It intercepts each error and sends error logs or messages to [Sentry](https://pub.dev/packages/sentry_flutter) service, dependind on severity of the error.
