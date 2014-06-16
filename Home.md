**Noodles** is an experimental bidirectional web-framework build on top of **Rack**! When said bidirectional, it has the possibility to handle requests via the [Websocket Protocol](http://www.websocket.org/). It is built on top of Rack and Websocket-Rack and has a Rails look and feeling, although written in a little bit more than 1000 lines of code.

It comes with the standard Rails-like best practice folder structure, encapsulating the Model View Controller pattern, extending it with a layer handling WebSocket connections as well as dividing the View layer into two parts: templates and views (handlebars like).

Since Noodles is pretty minimalistic and should work in high traffic and be scalable, it doesn't come with an assumption to what the Model layer should look like, so there is no ActiveRecord by default. Roll your own Object Relational Mappers like ActiveRecord or DataMapper, Object Document Mappers such as Mongoid or resort to key-value stores like Redis.

Modularity NO DSL.
