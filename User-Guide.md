## Library usage overview
The following diagram illustrates how the client application interfaces with the library.

![](https://raw.githubusercontent.com/wiki/joongonn/mHttp/images/library-usage-overview.png)

1. The user defines a **RouteTable**, mapping URL path patterns to their handlers
2. Which the **Backend** uses to determine where to send a request


## RouteTable

The `RouteTable` is basically a table of function pointers into the application space's class methods. It is constructed with a list of `Endpoint` instances:
```csharp
    public sealed class RouteTable : IEnumerable<Endpoint>
    {
        ......
        public RouteTable(params Endpoint[] endpoints) { ...
```
#### Endpoint
The `Endpoint` is defined as:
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
#### Route
And a `Route` may be constructed with a *pathTemplate pattern*:
```csharp
    public sealed class Route
    {
        ...
        public Route(string pathTemplate) {
```
The following pattern forms are currently supported:

1. **Literal match**
  * `/accounts`
2. **Path variable capture**
  * `/products/{id}/transactions`
3. **Trailing wildcard**
  * `/files/*`

## Handlers