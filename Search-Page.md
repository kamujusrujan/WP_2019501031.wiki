# Search Page Workflow

## Work Assigned
* To implement the search component of the webpage, which accesses the "books' table from the database and returns books which match the parameters given by the user.

## Work Done
* Once a user has logged in, they are given three options - homepage, logout and search.
* Once they chose the search option, the user can see 4 fields. Namely, ISBN, title, author and year. 
* The user can provide the details in any of these fields, and in the backend, the matching books are queried form the "Books" table.
* The search can also match the given parameters even if the user types in only a part of the ISBN, title, author or the year.
* In the backend the query syntax used is flask-sqlalchemy. 

## Work Left
* Minor bug fixes such as displaying a message if there are no books with the given parameters.
* Fix the bugs and test the webpage manually to make sure there aren't any bugs.