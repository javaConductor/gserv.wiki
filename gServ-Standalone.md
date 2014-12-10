
###gServ may be used as an HTTP sever to serve static content as well as REST resources
##Getting Started
###Prerequisites
1. Install Java 1.6+ and Set JAVA_HOME to point to the installation.
1. Install gServ
    - Linux
        - Download [gServ Installer](https://github.com/javaConductor/gserv/blob/master/gservInstaller-0.9.0.jar)
        - run installer <pre>java -jar gservInstaller-0.9.0.jar </pre>
    
    - Windows
        - Installer coming soon
        - Use Gradle, Run installApp task. Use the script in $buildDir/build/install/gserv/bin/gserv


1. Verify installation
    - type 'gserv' at the prompt

This should print the gServ version info to the console.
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
    GServ.Resource("/math"){
        get "/", {
            writeText "text/plain", "Welcome to our GServ Math example"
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
            writeText "text/plain",  msg
        }
    }
</pre>

##GServ Commandline Options
<div>
        <table>
            <tr>
                <th>Option</th>
                <th>Meaning</th>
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
                <td class="cmdLineOption">-d</td>  <td class="optionDescription">Default Resource</td>  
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
                <td class="cmdLineOption">-j </td>  <td class="optionDescription">Classpath (list of Jars separated by commas)</td>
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
        </table>
</div>