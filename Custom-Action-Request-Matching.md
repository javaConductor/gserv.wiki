#Custom Matching
Custom matching allows user-defined criteria.  Criteria may specify header values, including content type and accept. 

## Matching Pattern Custom Match on 

###Given
<pre>
new GServ().http {
    get "/books/:id:Integer?region=:region" , { bookId, region ->
        write "text/plain", "Book $bookId in region $region."
    }
}.start(8080);
</pre>

###Notes
Variable values are passed in-order to the handler closure.

###Match Examples
<pre>http://yourhost:8080/book/25?region=90</pre>
<pre>http://yourhost:8080/book/77777?region=XX</pre> 
<pre>http://yourhost:8080/book/10101010?region=ANY_THING</pre> 
<pre>http://yourhost:8080/book/0?region=ANY_THING</pre> 
