#Using Plugins


[gServ Groovy REST Server]([gServ Groovy REST Server])

## Using Built-in Plugins
- Compression
Supports Encoding-Type: gzip, compress
- CORS
- Client Caching (ETag-Weak/Strong)

####Notes:
The built-in plugins do not need to be registered - just declared inside the gServInstance. 

## Using Third-Party or Custom Plugins
The first thing we must do in order to use the plugin is register it with PluginMgr.

### Register Plugin
<pre>
        def pluginMgr = PluginMgr.instance()
        pluginMgr.register("coolPlugin", CoolPluginImpl.class)
</pre>
####Notes:
Use the public PluginMgr instance to register the plugins with gServ.  Once gServ knows about the plugins, you can declare it for use in your gServInstance. 

### Declare the Plugin to be used with a particular gServInstance.
<pre>
new GServ().plugins{
    plugins( "coolPlugin", [coolOption:true] )
}.http {
    cool() // call the cool() function which was added by the 'coolPlugin'
    get "/books/:id", { bookId -> 
        writeText "text/plain", "Getting book $bookId."
    } 
}.start(8080);
</pre>

####Notes:
To declare a plugin, use the 'plugins' function of GServ instance and pass the closure that defines the plugins for this gServInstance.  In this closure, call the function 'plugin(name,options)' for each plugin you would like to use in that gServInstance.  When using third-party plugins, be sure to read the plugin's documentation for any added Routes, Filters or new functions to the various definition closures (eg. ServerInstanceDef, ResourceActionDef, etc.)


