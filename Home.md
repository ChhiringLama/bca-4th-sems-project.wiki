## Welcome to the bca-4th-sems-project wiki!

### The main Objective of this project are as follows:
•	To develop a news portal project focused on providing a wide range of news across various categories. 
•	Our goal is to create a platform that offers a user-friendly browsing experience for the end users.
•	Create a dedicated news portal.

### Scope:
•	Users have the option to view news by category.
•	Users can also Search News by its name.
•	A User-Friendly UI for both the Users and Admins.
•	Admins of the system can Create, Edit and Delete normal admins.

###  Limitation:
•	Limited Categories, as by default we have only implemented handful of categories.
•	Basic Features such as comment and reviews are not available.

### Database Scheme 
The design describes we have 3 separate tables each containing details on an individual entity of the database. Post table has total of 8 attributes, User table has 7 and Categories table has 4. Each attributes on different tables play vital role to fetch the posts using query in SQL. Attributes of Users table alone is mostly required for login and authorization purpose. For example user with role set as “normal” do not have access to manipulate categories table.
![Database Design](https://github.com/ChhiringLama/bca-4th-sems-project/blob/main/project-wiki/databaseschema.drawio.png)


### Data Flow Diagram
The Level 1 Data Flow Diagram below shows the flow of data from one entity to another with 3 key processes. The focus of the model is how data goes thru each process before it goes to either end of the system or the entities. The fig explains how admin send an article data and it goes thru upload process, which goes thru maintain process where it is stored in the database. The viewers can either browse without sending search request or send a search request. The news article or the data from the database will go through display article process or the process 2 allowing viewers to view the article.

![DFD level 1](https://github.com/ChhiringLama/bca-4th-sems-project/blob/main/project-wiki/level1dfd.drawio%20(1).png)

### Use Case Diagram
The below use case diagram explores the 3 Actors with total of 7 Use cases that represents the specific functionality of our System. Each actor has its own use case and some use case overlaps with other actors as well. Viewers of the system has total of 3 use cases; they can search, browse news category and view an article. System Users are the Users who can only update the news and do nothing more. They take the combined responsibility with the main admin of updating news articles in the system. This means adding, deleting and editing an article. 
![Use Case Diagram](https://github.com/ChhiringLama/bca-4th-sems-project/blob/main/project-wiki/use%20case.drawio%20(1).png)