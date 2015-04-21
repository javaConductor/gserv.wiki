#Custom Matching
Custom matching allows user-defined criteria.  Criteria may specify header values, including content type and accept.  Actions may be defined with **custom matchers**.  There are 3 builtin matchers:
<pre>
onlyIfContentType( types... )
onlyIfAccepts( types... )
onlyIfHeader( header, values... )
</pre>

## Examples

### onlyIfAccepts
<pre>
GServ.Resource('/books') {
    get "/:id:Integer" , 
        onlyIfAccepts("text/json") { bookId ->
        def bk = service.getBook(bookId)
        writeJson [book: bk]
    }
}.start(8080);
</pre>

####Notes
If the request does not have an Accept header with 'text/json' a 404 status code may be returned to the client.

### onlyIfContentType
<pre>
GServ.Resource('/books') {
    put "/:id:Integer" , 
        onlyIfContentType("text/json") { Book book, id ->
        def bk = service.updateBook(id, book)
        writeJson [book: bk]
    }
}.start(8080);
</pre>

####Notes
If the request does not have an Content-Type header with 'text/json' a 404 status code may be returned to the client.

### onlyIfHeader
<pre>
GServ.Resource('/books') {
    get "/:id:Integer" , 
        onlyIfHeader('Accept-Encoding'."gzip") { bookId ->
        def bk = service.getBook()
        writeJson [book: bk]
    }
}.start(8080);
</pre>

####Notes
If the request does not have an Accept-Encoding header including 'gzip', a 404 status code may be returned to the client.
