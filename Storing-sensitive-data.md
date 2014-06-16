Rails has started using the <code>secrets.yml</code> file for storing sensitive data since version 4.1.
Noodles provides the same interface for storing sensitive data, a YAML file holding secrets that shouldn't be commited in source control.

The file can be found inside of <code>config/secrets.yml</code>. Besides storing plain text information, it also features support for rolling Ruby inside of the YAML file. It can evaluate Ruby via ERB, just like you would use in any of your applications.

Example of a **secrets.yml** file:
```yaml
development:
  session_secret: 'abc123sada3a3874rt4t634stAD34u8'
  github_id: "gyr19Fea5f3CK9e15c78b4c44234s6Efb7009b6"
  github_secret: <%= ENV['NOODLE_GITHUB_SECRET'] %>
test:
  session_secret: 'abc123sada3a3874rt4t634stAD34u8'
production:
  session_secret: 'abc123sada3a3874rt4t634stAD34u8'
```

**Warning:** The purpose of the secrets.yml file is to hold sensitive keys and encryption keys all in one place, and would totally loose purpose if added to source control. 

If using git, to prevent this, add <code>config/secrets.yml</code> to your <code>.gitignore</code>.