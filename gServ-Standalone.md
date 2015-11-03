
###gServ may be used as a standalone HTTP server to serve static content as well as REST resources written as Groovy scripts
##Requirements
Java 1.6+ on the PATH

##Install
Copy the contents of [dist folder on GitHub](https://github.com/javaConductor/gserv/tree/master/dist/) to a local folder. Add that folder to your PATH.

##Verify installation
  type 'gserv' at the prompt

This should print the gServ options to the console.
<h2>Serving Static Content</h2>
Here we serve static content from the <i>/public</i> folder on port 12000.
    <pre>
    prompt> gserv -s /public -p 12000
    </pre>

<h2>Serving REST Resources</h2>
<p>GServ may be used to serve static content along with dynamic REST resources</p>
<pre>
    prompt> gserv -s /public -r Math.groovy -p 12000
</pre>
The content of Math.groovy:
<pre>
    [Resource("/math"){
        get "/", {
            write "text/plain", "Welcome to our GServ Math example"
        }

        get "/:num1/:num2/:operation", { num1, num2, operation ->
            def ans = 0
            def msg = ""
            switch ( operation ){
                case "add" : ans = (num1 as int) + (num2 as int);
                case "subtract" : ans = (num1 as int) - (num2 as int);
                case "multiply" : ans = (num1 as int) * (num2 as int);
                case "divide" : ans = (num1 as double) / (num2 as double);
                    msg = "$operation($num1, $num2) = $ans"
                default:
                    msg = "Operation: $operation is not supported";
            }
            write "text/plain",  msg
        }
    }]
</pre>

##GServ Commandline Options
<div>
        <table>
            <tr>
                <th width="40%">Option</th>
                <th width="60%">Meaning</th>
            </tr>
            <tr>
                <td class="cmdLineOption">-s</td>  <td class="optionDescription">Static Content Folder</td>  
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
            <tr>
                <td class="cmdLineOption">-a</td>  
                <td class="optionDescription">The address to which to listen. Only requests for this particular IP address will be fullfiled. </td>
            </tr>
            <tr>
                <td colspan='2' class="optionExample"> Example: <pre>gserv -s /public -a 192.166.2.33 -p 12000</pre></td>
                </td>
            </tr>
            <tr>
                <td class="cmdLineOption">-p</td>  
                <td class="optionDescription">The port on which to listen. </td>
            </tr>
            <tr>
                <td colspan='2'> Example: <pre>gserv -s /public -p 12000</pre></td>
            </tr>
            <tr>
                <td class="cmdLineOption">-i</td>  <td class="optionDescription">GServ Instance Script</td>  
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
            <tr>
                <td class="cmdLineOption">-n</td>  <td class="optionDescription">Name of the application</td>  
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
            <tr>
                <td class="cmdLineOption">-d</td>  <td class="optionDescription">Default Resource</td>  
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
            <tr>
                <td class="cmdLineOption">--no-status-page</td>  <td class="optionDescription">Disables the status page.</td>  
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
            <tr>
                <td class="cmdLineOption">--status-path</td>  <td class="optionDescription">Path to use for the status page.</td>  
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
            <tr>
                <td class="cmdLineOption">-v</td>  <td class="optionDescription">Prints the current gServ version</td>  
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
            <tr>
                <td class="cmdLineOption">-r </td>  <td class="optionDescription">GServ Resource Scripts (separated by commas)</td>  
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
            <tr>
                <td class="cmdLineOption">--classpath </td>  <td class="optionDescription">Classpath (list of Jars separated by commas)</td>
            </tr>
            <tr>
                <td colspan='2'> Example: <pre>gserv -s /public -r This.groovy,That.groovy -j This.jar,That.jar</pre></td>
            </tr>
            <tr>
                <td class="cmdLineOption">-c</td>  <td class="optionDescription">GServ Config file name</td> 
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
            <tr>
                <td class="cmdLineOption">-x</td>  <td class="optionDescription">Sets the number of threads to use for request processing. Default: Number of processors on system + 1</td> 
            </tr>
            <tr>
                <td colspan='2'> </td>
            </tr>
        </table>
</div>

##GServ Deployment Configuration File

Gserv Config files are JSON files describing the appications to deploy.
The main elements are: https, plugin, apps, classpath.
<p>https - optional. element containing SSL information </p>
<p>plugins - optional. element containing plugins to register</p>
<p>apps - array element containing application configs for each instance to be deployed </p>
<p>classpath - optional. list of jar files with application dependencies </p>
Below is an example configuration file:
<div>
<pre>{
    "https":{
        "keyManagerAlgorithm": "SunX509",
        "trustManagerAlgorithm": "SunX509",
        "keystoreFilePath": "/Users/javaConductor/gserv.keystore",
        "keyStoreImplementation": "JKS",
        "password": "secretStuff",
        "sslProtocol" : "TLS"
    },
    "plugins": {
        "myPlugin":  "thirdparty.plugins.MyPlugin"
        },
    "apps" : [{
            "https": false,
            "name" : "singlePageMath",
            "resourceScripts" : ["resources/Resource1.groovy",
                                 "resources/Resource2.groovy"],
            "port" : 11111,
            "bindAddress": "127.0.0.1",
            "static_roots" : [ "/Users/javaConductor/public" ]
        },{
              "https": true,
              "name" : "singlePageMath2",
              "resourceScripts" : ["resources/Resource2.groovy"],
              "port" : 11112,
              "bindAddress": 127.0.0.1,
              "static_roots" : [ "/Users/javaConductor/public" ]
          }],

    "classpath" : ["/apps/lib/service1.jar","/apps/lib/service2.jar"]

}
</pre>
</div>