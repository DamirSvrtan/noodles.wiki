Noodles comes with a simple HTTP router, familiar to the one that Rails has. 

The <code>router.rb</code> file can be found under the <code>/config</code> folder of the default Noodles application. 

Noodles router supports four HTTP verbs: **GET**, **POST**, **PUT** and **DELETE**.

The routing API is quite simple, it hands out the same four verbs as down cased methods, and accepts two arguments: the request path as the first argument, and the name of the controller and action divided by a hash sign (#).

```ruby
Noodles.http_app.routes do
  get 'chat', 'chat#index'
  post "rooms", "rooms#create"
  put "rooms", "rooms#update"
  delete "logout", 'session#logout'
end
```

Notice:

```ruby
The names of controller classes must end with Controller, e.g. ChatController or HomeController, but when written as the first part of the second argument, they should be written only with the prefix of the controller, e.g. chat or home.
```
Besides accepting the name of the controller and action, 


