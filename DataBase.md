
# Database
* ## Ratings table 
1. This consists of data regarding the user reviews for books
2. Consists of a foreign key relationship between ratings("ISBN") to Book("ISBN") and rating("mail") to RegisteredUser("mail")


| Row Name | Row type|
| ------------- | ------------- |
| ISBN  | String, primary key  |
| mail  | String, primary key  |
| Star  | Integer |
| Description  | String|


* ## RegisteredUsers table
1.This consists of data regarding the user credentials 
| Row Name | Row type|
| ------------- | ------------- |
| mail| String, primary key  |
| name | String  |
| password | String|
| created_data| Datetype|
 
* ## Book table
1. This consists of data regarding the Books 

| Row Name | Row type|
| ------------- | ------------- |
| isbn| String, primary key  |
| title | String  |
| author| String|
| year | Integer|
 
