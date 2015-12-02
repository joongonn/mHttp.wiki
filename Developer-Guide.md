## Library overview
The internals of the library are laid out as such:

![](https://raw.githubusercontent.com/wiki/joongonn/mHttp/images/library-overview.png)

#### A. Http Backend 
The Http Backend

1. Consumes network input from the remote client
2. Converts it to the normalized `HttpRequest` ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/HttpRequest.cs)) form
3. Hands the request to the `Router` ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/Router.cs)) to get a future `Task<IHttpResponse>` ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/IHttpResponse.cs))
4. Awaits on the future and writes the response back to the client

#### B. Router
The Router (using the `RouteTable` ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/RouteTable.cs)))

1. Takes in a `HttpRequest` from the backend
2. Performs URL matching (and path-variables extraction) to resolve its *handler*
3. Hands the (converted) `Request` ([source](https://github.com/joongonn/mHttp/blob/master/mHttp/Http/Request.cs)) off to its resolved handler for execution
4. Returns the future `Task<IHttpResponse>` to the backend


#### C. RouteTable and Application (client code)