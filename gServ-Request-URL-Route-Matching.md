#URL Matching By Example

## Matching Static Pattern

###Given
<pre>
new GServ().http {
    get "/books/inventory", { -> 
        writeText "text/plain", "Here is the inventory."
    } 
}.start(8080);
</pre>
###Match Examples
<pre>http://yourhost:8080/books/inventory</pre>

## Matching Pattern with Variables

###Given
<pre>
new GServ().http {
    get "/books/:id", { bookId -> 
        writeText "text/plain", "Getting book $bookId."
    } 
}.start(8080);
</pre>
###Match Examples
<pre>http://yourhost:8080/books/24</pre>
<pre>http://yourhost:8080/books/45.45.34.55</pre>
<pre>http://yourhost:8080/books/anything</pre>

