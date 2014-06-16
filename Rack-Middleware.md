Noodles is built on top of Rack and Websocket-Rack, and accepts all kinds of Rack Middleware that is out there.

The default application currently uses **six** different middlewares:

### Rack::Session::Cookie

The Rack Session Cookie middleware is used for creating a session_id inside of a cookie kept inside of the web browser. The cookie name is rack.session and is encrypted with a given secret, passed as a second parameter.
The encryption key is passed as an second argument to the <code>use</code> method, as an hash parameter.
Example usage:

```ruby
use Rack::Session::Cookie, secret: 'ZZddsad88qj3d88r3jra8r3ka3t4t42145235dssa2'
```

The recommended way would be to put the key in the <code>secrets.yml</code> file under the <code>/config</code> folder inside of the application root folder. 
Example usage:
```ruby
use Rack::Session::Cookie, secret: Noodles.secrets.session_secret
```

### BetterErrors::Middleware

The BetterErrors middleware is used to show the stacktrace of the application, instead of the standard plain page with the error message 'Server exception'.

This should be used only in the development environment, so the best practice would be to leave it as:
```ruby
use BetterErrors::Middleware if Noodles.env.development?
```

### Rack::CommonLogger

The CommonLogger middleware is used for outputting the requests to the console, as well as stacktraces of errors that happen. It can also be modified to output to a specified file, but the standard usage is to output the log to the standard output:

```ruby
use Rack::CommonLogger, $stdout
```

### Rack::ContentType

ContentType middleware is used for setting the default Content-Type for the responses that don't set the Content-Type header. It defaults to setting it to 'text/html', but can be modified to set it to something else, such as 'text/plain':

```ruby
use Rack::ContentType, 'text/plain'
```
**Notice:** By default, Noodles sets the Content-Type header, this is used for plugging in other applications or responses served from Proc objects that don't set it properly.

### Rack::MethodOverride

Most browsers can only issue GET and POST requests, thus applications can have problems routing requests such as DELETE or PUT etc. This middleware looks for POST requests with the <code>_method</code> parameter, and modify their REQUEST_METHOD header to be the value of the method parameter.

### Rack::Static

Rack Static middleware is used for intercepting requests with a given path to hand out static files before they hit the application router. This is used for serving static files such as javascripts, stylesheets, fonts and images. The default path for static files in standard Noodles applications is the <code>public</code> folder, and it looks for files inside of folders <code>/css</code>, <code>/js</code> and <code>/images</code>. Besides for looking under these folders, it also looks for the <code>favicon.ico</code> file usually requested by the browser. This can be easily modifiable and names of the root folder as well as subfolders can be easily modifiable.
Example usage:

```ruby
use Rack::Static, urls: ["/css", "/images", "/js", "/favicon.ico"], root: "public"
```
