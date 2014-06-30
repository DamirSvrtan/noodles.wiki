Controllers are the glue that sticks the whole application, the intermediary between the requests, database communication and response rendering.

The routing has been covered in the Routing chapter and this section will describe how to handle incoming requests and responses.

All controllers must inherit or at least have the <code>Noodles::Http::Controller</code> in their ancestor chain. 

```ruby
class ChatController < Noodles::Http::Controller

  def index
    @users = User.all
    html :index
  end

end
```

### Methods

After defining an action as a public method of the controllers API, there are several objects that are accessible out of box: env, params, request and response.

The <code>env</code> object is a hash containing all the information received by the RACK API.

The <code>params</code> is a hash containing all the query parameters as well as path params from the request.

The <code>request</code> and <code>response</code> are just objects created from the <code>env</code> hash, also providing a way to view the received information. 

The <code>response</code> object holds three important informations: the status code, the headers and the body of the response. The default value for the status code is <code>200</code> and a header set by default is <code>Content-Type</code> with the default value of <code>text/html</code>.

The response objects is the final object that is forwarded to the Rack API as an response to the request.

There are couple of methods that can be used to modify the response object.

### Redirect
Redirect is a method that sends out a status code <code>302</code>, and a location header pointing to a new location. The redirect method works on a higher level, and accepts only one parameter: the redirecting path.
E.g:
```ruby
redirect '/about'
```
The <code>redirect</code> method is aliased also with <code>redirect_to</code>

### Render
Noodles doesn't use a <code>render()</code> per se, but uses several methods that determinate the response. Noodles can hand out response bodies as plain HTML, JSON, text or use one of Rubies templating engines to handle interpolation of variables and methods in HTML.

#### Render plain text:
```ruby
text 'This is just plain text'
```

This will send out a rack 'plain/text' response with the body you passed as a first argument.

#### Render a json response:

```ruby
json({ user_id: 1, role: 'admin' })
```

The JSON response can either be a Hash or an Array. They can be stringified by calling the <code>to_json()</code> method, but if not, Noodles will handle it out itself.

#### Render a HTML response:

There are four ways to render an HTML response: sending an plain html file, or using one of the templating languages that Noodles provides: :erb, :slim or :haml.

In all four cases, the files must reside in the 'templates' folder, inside of a folder with a lowercase name of the prefix of the controller. E.g. if there is a controller named <code>ChatController</code>, template files must be inside of the <code>app/templates/chat/</code> folder.

Each of the four ways have their own rendering methods:

```ruby
html 'index'
```
```ruby
erb 'index'
```
```ruby
haml 'index'
```
```ruby
slim 'index'
```

**Notice:** The convention is to name files with just one extension, e.g. a index file written in slim for a ChatController should be named <code>index.slim</code> and should reside in <code>app/templates/chat</code> folder.