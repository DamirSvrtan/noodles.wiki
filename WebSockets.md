Websockets in Noodles are used via the Websocket-Rack gem. It provides a client side like interface for the websocket protocol by defining four different callback methods: <code>on_open()</code>, <code>on_message()</code>, <code>on_close()</code> and <code>on_error()</code>.

Classes for handling Websockets in Noodles are called Handlers, so a websocket connection to a REQUEST_PATH <code>/chat</code> would point to a <code>ChatHandler</code>.

All Handlers inherit from <code>Noodles::Websocket::Handler</code>, which inherits from <code>Rack::Websocket::Application</code>, providing the methods mentioned above.

Defining a client side Websocket connection via JavaScript:

```javascript
var websocket = new WebSocket('ws://' + location.host + '/chat');

websocket.onopen = function(){
 console.log("Connected to the server");
}

websocket.onmessage = function(msg){
 console.log("Got a message from the server: " + msg);
}

websocket.onclose = function(){
 console.log("Disconnected from the server");
}

websocket.onerror = function(e){
 console.log("Error on the server");
}
```

Since the request path of the client initiated connection is <code>/chat</code>, there should be a <code>ChatHandler</code> on the server side:

```ruby
class ChatHandler < Noodles::Websocket::Handler

  def on_open env
    puts "Client connected"
  end

  def on_message env, msg
    puts "Message from the client: #{msg}"
  end

  def on_close env
    puts "Client disconnected"
  end

  def on_error(env, error)
    puts "Error occured: " + error.message
  end
end
```

That's it! This is all there is to creating connections with a Websocket client.
If messages are sent in a JSON format, feel free to require the json library, and simply parse them to a hash, and on return again transform to json.

Example:

```ruby
def on_message(env, msg)
  msg = JSON.parse(msg)
  new_msg = {msg: msg, user: user_id}.to_json
  send_data(new_msg)
end
```

Besides the four callbacks, there are a few methods that are available out of box:

#### send_data
Method for sending data only to that connection.

```ruby
def on_message(env, msg)
  send_data("Got your new message")
end
```
#### close_websocket
Closes that specific connection, usually used in cases when the connection is not authorized etc.

```ruby
def on_open(env)
  close_websocket if client_not_authorized?  
end
```

**Notice:** the <code>client_not_authorized?</code> is a fictive method, you have to define it to your application needs if you would like to use it.

#### register_connection!
Method for adding the connection to a internal collection of connections collected by the handler.

```ruby
def on_open(env)
  register_connection!  
end
```
#### unregister_connection
Method for removing the connection from the internal collection of connections collected by the handler.

```ruby
def on_close(env)
  unregister_connection!  
end
```

#### broadcast
Method for sending data to all registered connections including the connection that triggered the call.

```ruby
def on_message(env, msg)
  broadcast "Got a message: #{msg}"
end
```

#### broadcast_but_self
Method for sending data to all registered connections excluding the connection that triggered the call.

```ruby
def on_message(env, msg)
  broadcast_but_self "Got a message: #{msg}"
end
```