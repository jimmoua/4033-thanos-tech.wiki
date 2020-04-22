# Accessing The Database
Our database is being hosted by Amazon Web Services (AWS). It's a MySQL database, so we're using the MySQL package found [here](https://www.npmjs.com/package/mysql) to connect to it.

The connection is already implemented in a file and is exported. All you have to do is call that module.

The module containing the database connection sits in the `db_files` folder and is named `db.js`.

```
├── api
├── db_files
│   ├── db.js <----- file containing database connection module
│   ├── ...
├── docs
├── misc
├── node_modules
├── npm-debug.log
├── package.json
├── package-lock.json
├── public
├── readme.md
├── routes
├── server.js
└── views
```

```javascript
// Make sure the path matches the directory you're in.
const db = require('./db_files/db.js');

// To make a query to the database, use the .query function.
// These queries have to be valid  MySQL syntax as well.
db.query('SELECT * FROM STUDENT;', (err, result) => {
  if(err) throw err;
  // result == an arrow of rows from the STUDENT table
})
```