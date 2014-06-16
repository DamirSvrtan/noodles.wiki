Unlike Rails, Noodles doesn't have a method that handles cookie setting and deletion under the hood, but Noodles rather sets them natively in the response object (separating the response from the request logic).

Cookies are only accessible in HTTP controllers, within the response object. The response object is an instance of the Rack::Request class, containing by default the status code of <code>200</code> and setting the <code>Content-Type</code> header to <code>'text/html'</code>.

### Viewing cookies

Cookies can be viewed on the request objects, and it only shows cookies that were sent in the requests, not the ones set in somewhere previously in the application. They are retrieved in a hash, the key being the name of the cookie, and value representing the value of the cookie.

```ruby
request.cookies
```


### Setting cookies
Cookies can be set by calling the <code>set_cookie()</code> method on the response object, with multiple options. The <code>set_cookie()</code> can accept two types of parameters.

First use case:

```ruby
response.set_cookie "user_id", 1
``` 

This method above returns in the response headers a cookie <code>user_id</code> with a value of 1. However, this also sets the path for the cookie, being the requests path. E.g. if a visited route was '/chat', the cookie would only be set for that path.

If the cookie should be set globally, the second syntax should be used:

```ruby
response.set_cookie "user_id", value: 1, path: "/"
```

### Deleting cookies

Deleting cookies is also handled through the response object, using the <code>delete_cookie()</code> method.
To simply delete a cookie, pass the name of the cookie as the only parameter, e.g:

```ruby
response.delete_cookie "user_id"
```