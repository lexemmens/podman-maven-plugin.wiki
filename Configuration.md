With respect to configuration, it is important to outline the difference to the plugins configuration and configuration that is required by the plugin to work.

### Configuration required by te plugin
This plugin requires for _all_ configured registries to have credentials present in the Maven settings file (usually located in `~/.m2/settings.xml`). Registry
configuration should look like this:
```XML
<server>
  <id>examle-registry.com</id>
  <username>username</username>
  <password>password</password>
</server>
```

### Plugin configuration
dfdf