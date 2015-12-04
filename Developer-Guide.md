# Library overview
The internals of the library are laid out as such:

![](https://raw.githubusercontent.com/wiki/joongonn/mHttp/images/library-overview.png)


## A. Http Backend 
The Http Backend

1. Consumes network input from the remote client
2. Converts it to the normalized `HttpRequest` ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/HttpRequest.cs)) form
3. Hands the request to the `Router` ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/Router.cs)) to get a future `Task<HttpResponse>` outcome ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/HttpResponse.cs))
4. Awaits on the future and writes the response back to the client


## B. Router
The Router

1. Takes in a `HttpRequest` from the backend
2. Enumerates the **RouteTable**, performs URL matching (and path-variables extraction) on the request to resolve its associated *Endpoint*
3. Hands the (converted) `Request` ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/Request.cs)) off to the resolved Endpoint *handler* for execution
4. Returns a future `Task<HttpResponse>` of the handler outcome to the backend


## C. RouteTable

The `RouteTable` ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/RouteTable.cs)) bridges the library into the client application code space. It composes a collection of *Endpoints* which define what client code methods to invoke for handling requests.
##### Endpoints
An Endpoint associates a **URI path pattern** (represented by the `Route` class ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/Routing/Route.cs))) to its **Handler**. Examples of path patterns include
* `/accounts`
* `/accounts/{id}/history`
* `/files/*`

A handler takes a `Request` and returns a `Task<HttpResponse>`, ie. a handler is a function conforming to the `Func<Request, Task<HttpResponse>>` type signature. The `Endpoint` class ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/Routing/Endpoint.cs)) is implemented as such
```csharp
    public class Endpoint
    {
        public Method Method { get; protected set; }
        public Route Route { get; protected set; }
        public Func<Request, Task<HttpResponse>> Handler { get; protected set; }

        protected Endpoint() { }

        public Endpoint(Method method, Route route, Func<Request, Task<HttpResponse>> handler)
        {
            Method = method;
            Route = route;
            Handler = handler;
        }
    }
```

## D. Handlers & Application code
The library restricts handlers to the normalized form of `Func<Request, Task<HttpResponse>>`; the application code will thus be required to implement its (endpoint) methods signature to match before they may be accepted by the `Endpoint` class for construction and insertion into the `RouteTable`.

This restriction can be somewhat ameliorated with *function lifting*. The [Handlers namespace](https://github.com/joongonn/mHttp/tree/master/mHttp/Http/Handlers) provides helper methods to lift possibly commonly desired application method shapes to the required form.

