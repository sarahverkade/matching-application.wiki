## MongoDB Atlas

In order to make my code dynamic and preform CRUD operations, I needed a Database to store my data. I used MongoDB Atlas. I gave my database a name and I made a collection. A collection in MongoDB is a record of documents. E.g. a document that holds data/values of a user like a name, a gender and e-mailadress. For my application I needed a collection for my users. When someone registers an account I want those values to be stored in that collection. I also want to be able to find that data when I need it and update it when a user want to edit their account information. 

### How to connect 

I created an account on Mongodb.com and started building my database and collection. I named my database 'backendApp' and made a collection named 'users'. MongoDB provides 3 ways to connect to your database: 
- Connect with the Mongo Shell 
using MongDB's interactive Javascript interface
- Connect your application
using MongoDB's native drivers
- Connect using MongoDB Compass
visualise your data with MongoDB's GUI

### What I chose 

The last one is the most user friendly but I decided to go with the second: Using the native driver. I found this to be just as easy to control since MongoDB provides a connection string that I can copy and implement in my code. All I had to do was change my username, password in the string and it was ready to use.

In my .env file I made two variables to store the name of my database and my username and password. I than referred to those variables in my index.js file. 

<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/databaseVars.png" width="400px">

### My database structure 

Below is an example of what my Database structure looks like. 


<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/databaseStructure.png" width="400px">

### Sources

https://www.mongodb.com/
https://docs.mongodb.com/manual/