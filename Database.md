## our database:

We decided to use Mongodb, MongoDB is a cross-platform document-oriented database program. MongoDB is a NoSQL database program, and it uses JSON-like documents. The main reason we are using MongoDB, is because you can make 1 free database, and it has server-side JavaScipt execution. This means that JavaScript can be used in queries, aggregation functions (such as MapReduce), and sent directly to the database to be executed. MongoDB also can be used serverless, which is also very handy.


## our database structure:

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
| likes             | object        | userid: value              |
| verified          | boolean       | true or false              |


## Database access:

We made a couple more users, within our mongodb organisation, with personal accounts every team member is able to use the database.





# Resources

MongoDB. (n.d.). Why Use MongoDB & When to Use It? Retrieved June 16, 2020, from https://www.mongodb.com/why-use-mongodb