<h1>How to use Studentals</h1>

<h2>Studentals Prerequisites</h2>
Two requirements are needed to ensure that Studentals can run properly:
* XAMPP
* Node.js

XAMPP allows access to a MySQL database where the data for Studentals will be stored.
Node.js is a Javascript runtime and server framework in which Studentals was made on.
These items need to be installed and the MySQL database for Studentals and must be set-up before the application can run successfully. 

To install these items follow these steps: 
1. Install XAMPP following the directions found on: https://www.apachefriends.org/download.html
2. Install the LTS version of Node.js found on: https://nodejs.org/en/ 

To set up Studentals' databases: 
1. Start XAMPP and start up the Apache Web Server and MySQL server in the Manage Servers tab by selecting "Run." 
![](https://github.com/chrisnguyenhi/studentals/blob/master/img/xampp.png)
2. cd into the "scripts" directory of Studentals and enter "node create_database.js"
This will create the database and tables for Studentals.
3. Enter "cd .." to return to the root directory

<h2>How to run Studentals</h2>
Once Studentals' databases are setup, Studentals can be run using the "node server.js" command

<h2>How to use Studentals</h2>

![](https://github.com/chrisnguyenhi/studentals/blob/master/img/index.png)

1. Register for a Studentals account and follow the on-screen instructions after making an account

![](https://github.com/chrisnguyenhi/studentals/blob/master/img/register.png)

2. Login to Studentals to see the Studentals main page

![](https://github.com/chrisnguyenhi/studentals/blob/master/img/main.png)

3. Select Browse to Browse existing housing listings
4. Select Sell to sell or sublet housing and fill out the appropriate form fields
NOTE: To prevent spam posts, no two housing names can be the same. 

![](https://github.com/chrisnguyenhi/studentals/blob/master/img/sell.png)
