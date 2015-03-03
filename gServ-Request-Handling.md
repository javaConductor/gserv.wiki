#Request Handling
Requests are handled by **action functions**.  All path variable values will be passed to the action function in order. Each HTTP method is described below:

##Get Requests
<pre>
    get "/books/:id", { id -> 
        write "text/plain", "Here is the inventory."
    }
</pre>

##Put/Post Requests
<pre>
    put "/books/:id", {instream, id ->
        // Parse the JSON input stream 
        Map data = to.json(instream)
        // save the data somewhere
        def ok = someService.save( id, data )   
        writeJSON [success:ok]
    }
</pre>

##Request Context
The request context represents the current request 

##Implicit Conversions
On PUT/POST requests, the first argument to the action function is in the input stream to the data being sent.
However, if the first argument is declared as a String or byte[] then that argument will be converter to that type. 
<pre>
    put "/user/:userId/posts/:topicId", {String commentText, userId, topicId ->
        // save the data somewhere
        def ok = someService.savePost( userId, topicId, commentText )   
        writeJSON [success:ok]
    }
</pre>
In the above example, the first argument passed to the action function, _commentText_, is of type String. By default, this works for types String and byte[].  To implicitly convert input into other types, conversion functions may be declared in the server config. Let's see an example:
<pre>
class Post {
    def userId, topicId, commentText
}

gserv.http {
    conversion(Post.class){ instream ->
        def data = new JSONSlurper().parse(instream)
        new Post(userId: data.userId, 
            topicId: data.topicId, 
            commentText: data.commentText)
    }

    put "/posts/:topicId", {Post post, topicId ->
        // save the data somewhere
        def ok = someService.broadcastPost( topicId, post)   
        writeJSON [success:ok]
    }
}
</pre>
In the above example, the first argument to the action function is of type Post.  The argument was converted by the conversion defined in the server config.

##Action Function Delegate
There are built-in functions available to every action function.

The following is list:
   - write(byte[] data) - writes data and closes connection
   - write(contentType, byte[] data) - sets Content-Type header to _contentType_ then writes data and closes connection
   - writeJson(Map | List) - writes Map or List as JSON document data and closes connection
   - error(int status, String message) - sets status, sends text message then closes connection
   - header(String httpHeader, String headerValue) - sets header on response
   - location(uri) - sets the location header to _uri_
   - contentType(contentType) - sets Content-Type header on response 
   - redirect(url) - Issues HTTP Redirect (302), sets Location header to the new location.
   - link(actionName, data) - creates a URI to a named-action 




