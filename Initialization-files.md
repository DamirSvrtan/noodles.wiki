Initialization files in Noodles can reside anywhere you want them to. However, a convention would be to put them inside of the <code>config</code> folder.

Example of a initialization file would be a file holding the configuration for a connection to the Mongo DataBase. 

If used with the the <code>Mongoid</code> gem, it would need a YAML file holding the database name and it's address:

```yaml
development:
  sessions:
    default:
      database: noodle_db
      hosts:
        - localhost:27017
```

Simply place it in the config folder, an require it in the <code>init.rb</code> file, that is requested by the <code>config.ru</code> file to get all the information it needs.

Example of loading the configuration file in the <code>init.rb</code>

```ruby
require 'mongoid'
mongo_yml_path = File.expand_path '../mongoid.yml', __FILE__
Mongoid.load!(mongo_yml_path, :development)
```