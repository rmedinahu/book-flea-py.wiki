*FURPS+*

#### FUNCTIONAL REQUIREMENTS (what the program should do?)
* The program should present data to users, for buying and selling textbooks. 
* The program should run a database of items for sell, and items sold. 
* Users must be able to log in, create accounts, and modify account information. Users must be able to complete monetary transactions.	

#### USABILITY REQUIREMENTS (what the program should look like?)
* The program should be a simple web deployment. 
* It should not in any way resemble a highlands webpage, as to not be confused with the book store that robs students.
* Should display items, with a photo, price, and description. 
* Should be able to search for books.
* Users will need to log in to purchase items, but not to browse.
* Categories for books should display on a sub menu.
* Shopping cart should show items users want to buy.
* Shortcut to homepage with our logo on every page.

#### RELIABILITY REQUIREMENTS (how reliable the system should be?)
* The system should have 100% reliability for transactions and delivery. 
* 100% reliability for maintaining database inventory accuracy. 

#### PERFORMANCE REQUIREMENTS (how efficient should the system be?)
* The program will be on a fairly small scale. Efficiency is of little concern. 
* Seasonal spikes may occur, but are still not concerning. 
* Traffic should not exceed an amazon T1 micro web server traffic allocation. 
* Should support at least 2500 users, up to 10,000 users.

#### SUPPORTABILITY REQUIREMENTS (how easy should the be to support?)
* The program should be easy to support. 
* There are very few functions, and support should be simple. We will provide a FAQ section. 

#### DESIGN REQUIREMENTS (design constraints?)
* Responsive Web application must be able to render on any size screen. 

#### IMPLEMENTATION REQUIREMENTS (contraints on the way the software is built)
* Must be designed using python django. 

#### INTERFACE REQUIREMENTS (interfaces with other systems?)
* We will need to integrate a third party payment processing system into our app.

#### PHYSICAL REQUIREMENTS (hardware requirements?)
* T1 micro virtual machine on AWS.