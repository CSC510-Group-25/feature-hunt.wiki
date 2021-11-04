
# Getting Started with Database Development

## Connection

#### STEP 1) Make an account on Mongo Cloud Atlas 
<img width="700" alt="Screen Shot 2021-09-19 at 5 25 04 PM" src="./public/Mongo.png">

![](https://raw.githubusercontent.com/CSC510-Group-25/feature-hunt/main/public/Mongo.png)


#### STEP 2) Make a Database and grab the credentials by clicking on connect
<img width="700" alt="Screen Shot 2021-09-19 at 5 25 04 PM" src="./public/Db.png">  

![](https://raw.githubusercontent.com/CSC510-Group-25/feature-hunt/main/public/Db.png)


#### STEP 3) Change the connection string in the following files:

docker-compose.yml: DB=YOUR CONNECTION STRING

start_server.sh: export DB=YOUR CONNECTION STRING

## Database Setup

These images show how we set up our database in MongoDB.

### Collections setup

**Note that user_projects is NOT used in any files as of yet.**

![](https://raw.githubusercontent.com/CSC510-Group-25/feature-hunt/group25-improvements/docs/db-setup-screenshots/Screenshot%202021-11-03%20feature%20hunt%20collections.png)


### Products collection
**This image shows the entry fields of a product.**

![](https://raw.githubusercontent.com/CSC510-Group-25/feature-hunt/group25-improvements/docs/db-setup-screenshots/Screenshot%202021-11-03%20feature%20hunt%20product.png)

### Product -- further details
![](https://raw.githubusercontent.com/CSC510-Group-25/feature-hunt/group25-improvements/docs/db-setup-screenshots/Screenshot%202021-11-03%20product%20closeup.png)



### users collection. 

**Note that the password encryption is the result of bcrypt. It's not recommended to add entries here manually--instead, launch the app (see README) and sign up as a new user.**

![](https://raw.githubusercontent.com/CSC510-Group-25/feature-hunt/group25-improvements/docs/db-setup-screenshots/Screenshot%202021-11-03%20users.png)



