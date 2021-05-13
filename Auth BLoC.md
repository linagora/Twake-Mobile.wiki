## Auth BLoC
This BLoC is responsible 3 things: 
1. for authenticatng user
2. for prolonging user token upon expiration
3. for providing the [Api](Api) service with the fresh headers for authorization of outgoing requests
