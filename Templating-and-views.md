Noodles has a more complicated templating and view logic than Sinatra or Rails, but that's what's makes it flexible.

### Templates

Templates in Noodles are what views are in Rails or Sinatra. They are just basic layouts written in ERB, HAML or SLIM, and used for presentation.

### Views

Views are the middle layer between Controllers and Templates, ensuring that controllers have nothing to do with the view logic. They can be separated per Controller, or one can be used across all Controllers by defining them in the main Controller called <code>BaseController</base>.

Views are set by using the <code>view()</code> class method of the <code>Noodles::Http::Controller</code>.
By default a boilerplate Noodles application comes with a <code>BaseController</code> that uses the <code>BaseView</code>:

```ruby
class BaseController < Noodles::Http::Controller
view BaseView
end
```

and the BaseView is a class that can be inherited by other View class, but doesn't have to.

In the View files, there can be multiple methods defined that can be used inside of the desired Template, and that have access to all instance variables that are defined in the Controller.

Example:

```ruby
class ChatController < BaseController
view ChatView
  def show
    @chat_room = Room.find(params['id'])
    @chat_room.users << current_user
    slim 'show'
  end
end
```

```ruby
class ChatView
  def online_users
    User.online_users
  end

  def chat_room_name
    @chat_room.name
  end
end
```

Now both the <code>online_users</code> method and the <code>@chat_room</code> instance variable can be used inside of the <code>show.slim</code> template.

```slim
h1 Chat Room Show Page
= "name: #{chat_room_name}"
- online_users.each do |user|
  = user.name
```

**Explanation: **Basically what Noodles does, is takes all the instance variables from the ChatController instance and creates a new ChatView instance, assigning all those instance variables to it.
Having all the methods defined in the ChatView, it can access both methods defined in the view itself, and has access to all instance variables from the ChatController instance.