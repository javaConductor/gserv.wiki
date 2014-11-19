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

## Matching Pattern with Type Constrained Variables

###Given
<pre>
new GServ().http {
    get "/books/:id:Number", { bookId -> 
        writeText "text/plain", "BookId is a Number."
    }
}.start(8080);
</pre>

###Notes
The value 'bookId' will be of type BigDecimal.

###Match Examples
<pre>http://yourhost:8080/books/24</pre>
<pre>http://yourhost:8080/books/45.45</pre>
<pre>http://yourhost:8080/books/76667645.343233546</pre>


## Matching Pattern with Variables Conforming to Regular Expression

###Given
<pre>
new GServ().http {
    get "/bySSN/:ssn:`\\d\\d\\d\\-\\d\\d\\-\\d\\d\\d\\d`" , { ssn ->
        writeText "text/plain", "SSN is $ssn."
    }
}.start(8080);
</pre>

###Notes
The regular expression in surounded in backtick 
characters (`).
The backslashes need to be doubled so the compiler will know you mean a literal back slash and not a control character.

###Match Examples
<pre>http://yourhost:8080/byssn/123-54-4343</pre>
<pre>http://yourhost:8080/byssn/000-00-0000</pre>


## Matching Pattern with Static Query

###Given
<pre>
new GServ().http {
    get "/books/all?region=UK" , {  ->
        writeText "text/plain", "Books with Uk Region."
    }
}.start(8080);
</pre>

###Notes
The query paramewters are matched verbatim. Any request without query value (region=UK) will NOT match.

###Match Examples
<pre>http://yourhost:8080/books/all?region=UK</pre>
<pre>http://yourhost:8080/books/all?region=US</pre> -- FAILS



## Matching Pattern with Variable Query

###Given
<pre>
new GServ().http {
    get "/books/all?region=:region" , { region ->
        writeText "text/plain", "Books with $region Region."
    }
}.start(8080);
</pre>

###Notes
Any request without query parameter 'region' will NOT match.  The parameter value is passed to the closure.

###Match Examples
<pre>http://yourhost:8080/books/all?region=UK</pre>
<pre>http://yourhost:8080/books/all?region=XX</pre> 
<pre>http://yourhost:8080/books/all?region=ANY_THING</pre> 
