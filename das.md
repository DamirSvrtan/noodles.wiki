```ruby
def index
  response.headers['Content-Type'] = 'text/event-stream'
  Post.on_create do |slide|
    response.stream.write(sse({slide: slide}, {event: 'slide'}))
  end
rescue IOError
  # Client Disconnected
ensure
  response.stream.close
end
```