Handling sessions in Noodles is quite easy. Sessions can be accessed in Controllers and Handlers, but can only be modified in HTTP Controllers. 

Because of the way that the underlying Rack::WebSocket works, cookies as well as sessions can only be viewed as part of the request, but not also be set to be sent as a part of the response to the client (this makes websockets work so fast).

Accessing the session hash inside of both Controllers and WebSocket Handlers can be done by calling the <code>session()</code> method inside of any of the actions or callbacks. 

The session method is just an accessor for the env hash key <code>rack.session</code>, brought by the request and passed down to the response.

Under the hood, session is just a hash of key-value pairs, and by default holds only the <code>session_id</code> inside of it. If for any reason the session is not loaded, just call the private method <code>load!</code> on it to load all the data.

Examples of working with the sessions in Noodles:

```ruby
session[:user_id] = 1
session[:user_id]
=> 1
session[:session_id]
=> "949392bbe329d89cd6a9d88f18e0ac985b1b91b3252d156ddbb8b197c4bb06cb"
```

It uses a variation of ActiveSupports HashWithIndifferentAccess, so keys set as Strings can be fetched with their Symbol equivalent and vice versa.