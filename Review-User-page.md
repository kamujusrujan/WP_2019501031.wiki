# Review User page Workflow



## Task
 Implement the user review functionality.

## To do list
* Database to store user reviews and possible relations with other tables
* Implement a user review section so that users can review the book

## Implementation 
* ### Database Design

1. Ratings table 

| Row Name | Row type|
| ------------- | ------------- |
| ISBN  | String, primary key  |
| mail  | String, primary key  |
| Star  | Integer |
| Description  | String|

2. As we know, there can be only one review for a user and book. Keeping this mind, I have designed a table that has a composite primary key (isbn,mail)

3. The mail and ISBN provided in the table must be present in respective RegisteredUsers table and Books table. For this, I have a foreign key relationship between ratings("ISBN") to Book("ISBN") and rating("mail") to RegisteredUser("mail")

4. This relation between tables Ratings,RegisteredUsers and Books will also help in fetching reviews with their respective username and book details

* ### Review Section

1. We have planned to implement the review section in the book page itself. 

2. Implemented in a way such that it takes the rating score from 1 to 5 and review description from user.

3. Taking these inputs from user and sends a POST request to the book page. Before adding to the database, we have to handle duplicate error key which can  be raised by SQLAlchemy when we trying to insert multiple rows of same primary key.




## Note
1. The user should be logged in to proceed with any of the functionality provided
2. Careful when inserting data into tables, make sure to run a query to find any existing row  













