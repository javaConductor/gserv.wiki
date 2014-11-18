#Bundled Plugins

## Pre-Registered Plugins
- Compression
- CORS
- Client Caching (ETag-Weak/Strong)

## Using Existing Plugins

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
To declare a plugin, use the 'plugins' function of GServ instance and pass the closure that defines the plugins for this gServInstance.  In this closure, call the function 'plugin(name,options)' for each plugin you would like to use in that gServInstance.
