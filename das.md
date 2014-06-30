```ruby
def index
  response.headers['Content-Type'] = 'text/event-stream'
  User.before_create do |user|
    response.stream.write(sse({user: user}, {event: 'new_user'}))
  end
rescue IOError
  # Client Disconnected
ensure
  response.stream.close
end
```