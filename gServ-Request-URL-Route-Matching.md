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
