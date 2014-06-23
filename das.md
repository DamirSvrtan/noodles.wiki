```ruby
"SERVER_SOFTWARE"=>"thin 1.6.2 codename Doc Brown",
"SERVER_NAME"=>"localhost",
"rack.version"=>[1, 0],
"rack.errors"=>#<IO:<STDERR>>,
"rack.multithread"=>false,
"rack.multiprocess"=>false,
"rack.run_once"=>false,
"REQUEST_METHOD"=>"GET",
"REQUEST_PATH"=>"/",
"PATH_INFO"=>"/",
"REQUEST_URI"=>"/",
"HTTP_VERSION"=>"HTTP/1.1",
"HTTP_HOST"=>"localhost:9000",
"HTTP_CONNECTION"=>"keep-alive",
"HTTP_CACHE_CONTROL"=>"max-age=0",
"HTTP_ACCEPT"=>
"text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8",
"HTTP_USER_AGENT"=>
"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_8_4)",
"HTTP_ACCEPT_ENCODING"=>"gzip,deflate,sdch",
"HTTP_ACCEPT_LANGUAGE"=>"en-US,en;q=0.8,de;q=0.6,hr;q=0.4,sl;q=0.2",
"HTTP_COOKIE"=> 
"provider=github; rack.session=BAh7B0kiD3Nlc3Npb25faWQGOgZ;"
"GATEWAY_INTERFACE"=>"CGI/1.2",
"SERVER_PORT"=>"9000",
"QUERY_STRING"=>"",
"SERVER_PROTOCOL"=>"HTTP/1.1",
"rack.url_scheme"=>"http"
```

```ruby
[200, {'Content-Type' => 'text/html'}, ["<h1>Index Page</h1>"]]
```

```ruby
require 'rack'
class App
  def call(env)
    [200, {'Content-Type' => 'text/html'}, ["<h1>A Rack Application</h1>"]]
  end
end
run App.new
```