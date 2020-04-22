# Search Page Workflow

## Work Assigned
* To implement the search component of the webpage, which accesses the "books' table from the database and returns books which match the parameters given by the user.

## Work Done
* Once a user has logged in, they are given three options - homepage, logout and search.
* Once they chose the search option, the user can see 4 fields. Namely, ISBN, title, author and year. 
* The user can provide the details in any of these fields, and in the backend, the matching books are queried form the "Books" table.
* The following is the approach taken:
1.  By using the "POST" method we can get the parameters given by the user. If the user doesn't give input for a specific parameter, then it is taken as an empty string.
2. Since search needs to work even when the user provides incomplete information, an '%' is added as the prefix and suffix so that there can be any number of characters before and after.
3. Then by using flask-sqlalchemy we can query from the "Books" table and retrieve all the books which match the parameters and return them in a list.
4. This list is then passed as a parameter to the search page, so that all of these can be displayed with a link which takes the user to the book page.
 
## Work Left
* Minor bug fixes such as displaying a message if there are no books with the given parameters.
* Fix the bugs and test the webpage manually to make sure there aren't any bugs.