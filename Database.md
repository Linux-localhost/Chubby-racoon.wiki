## our database:

We decided to use MongoDB, MongoDB is a cross-platform document-oriented database program. MongoDB is a NoSQL database program, and it uses JSON-like documents. The main reason why we are using MongoDB is that MongoDB is a new concept within programming, so we were curious about it and decided to pick it, we also picked this because the lectures were based on MongoDB.


## our database structure:

## user

| Tables            | type          | value                      |
| -------------     |:-------------:| -----:                     |    
| _id               | primary key   | auto-increment             |
| username          | string        | Rowin                      |
| email             | string        | rowin_ruizendaal@gmail.com |
| password          | string        | Hashed secret              |     
| gender            | string        | female                     |
| age               | integer       | 22                         |
| city              | string        | Amsterdam                  |
| characteristics   | array         | 0:excited 1:happy 2:goddess|
| picture           | string        | photo-Rowin.png            |
| likes             | Array         | userid: value              |
| dislikes          | Array         | userid: value              |
| verified          | boolean       | true or false              |

## First login
| Tables            | type          | value                      |
| -------------     |:-------------:| -----:                     |    
| _id               | primary key   | auto-increment             |
| email             | string        | sample@gmail.com           |


## Database access:

We made a couple more users, within our MongoDB organization, with personal accounts every team member is able to use the database.
![login](https://raw.githubusercontent.com/wiki/Linux-localhost/Chubby-racoon/images/database-access.png)




# Resources

MongoDB. (n.d.). Why Use MongoDB & When to Use It? Retrieved June 16, 2020, from https://www.mongodb.com/why-use-mongodb