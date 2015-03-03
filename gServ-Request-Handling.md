#Request Handling
Requests are handled by **action functions**.  All path variable values will be passed to the action function in order. Each HTTP method is described below:

##Get Requests
<pre>
    get "/books/:id:Integer", { id -> 
        def bk = someService.getBook(id)
        writeJson asMap(bk)
    }
</pre>
In the above example, the path variable _id_ is converted to a Long before it is passed to the action function.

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

##Delete Requests
<pre>
    delete "/books/:id", {id ->
        // remove the book
        def ok = someService.removeBook( id )   
        writeJSON [success:ok]
    }
</pre> 

##Request Context
The request context represents the current HTTP request and accessible from within an action function. For secured calls, the context can contain the user's Principal object. Each request context has an id() method which returns a unique id for each request.
<pre>
    put "/books/:id:Integer", { id -> 
        def requestId = requestContext.id()
        def requestPath = requestContext.requestURI.path()
        def requestMethod = requestContext.requestMethod()
        someService.updateRequestLog(requestId, requestMethod, requestPath)
        def bk = someService.getBook(id)
        writeJson asMap(bk)
    }
</pre>
In the above example, we used the builtin **requestContext** object to update a request log with current request information. 
 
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
        new Post(userId: data.userId, topicId: data.topicId, commentText: data.commentText)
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
Along with the RequestContext, there are built-in functions available to every action function.

The following is a list:
-    write(contentType, byte[] data) - writes data and closes connection
-    writeJson(Map | List) - writes Map or List as JSON document data and closes connection
-    error(int status, String message) - sets status, sends text message then closes connection
-    header(String httpHeader, String headerValue) - sets header on response
-    location(uri) - sets the location header to _uri_
    

