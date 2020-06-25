## Keep files seperate to have a cleaner environment


To keep our files seperate we use router, router allows us to make diffrent routes wich are stored in diffrent files,

## Export javascript files

**router.js**:
```js
// Pages required
const homepage = require('./src/index');
const login = require('./src/log-in');
const register = require('./src/register');
const users = require('./src/users');
const swipe = require('./src/swipe');
const notification = require('./src/notification');
const nomatches = require('./src/nomatches');
const verify = require('./src/verify');
const forgotpassword = require('./src/forgot-password');
const resetpassword = require('./src/reset-password');
const introduce = require('./src/introduce');
```

Here we make new variables to require our javascript file inside the routes/src file

```
// Make routes
router.use('/', homepage);
router.use('/', login);
router.use('/', register);
router.use('/', users);
router.use('/', swipe);
router.use('/', notification);
router.use('/', nomatches);
router.use('/', verify);
router.use('/', forgotpassword);
router.use('/', resetpassword);
router.use('/', introduce);
````

Here we make sure that the router uses the variables we declared above we use '/' because inside the src folder files we already have given a path for example:
```js
router.get('/inloggen', (req, res) => {
  res.render('inloggen.ejs');
});
```

inside each src/route file:

```js
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
  res.render('index.ejs');
});

module.exports = router;
```
This allows us to render a page while we go to the main page, we also need express en router to export this file as a router function/variable

Now we can connect our router to our app with:

```js
app.use(require('./routes/router'));
```

This allows us the make use of the router file that contains all of our paths

## Export functions

We can also make functions, and these functions we can export:

```js
const logout = (req, res) => {
    req.session.destroy((err) => {
		if (err) {
			res.redirect('/profile');
		}
		res.redirect('/login');
	});
};

module.exports = logout;
```

As we can see we made a const function of logout and at the end of the file we export that function so that we can use this function

```js
logout = require('./routes/logout')

get('/logout', logout)

```

## export Multiple methods and values:

```js
const getName = () => {
  return 'Jim';
};

const getLocation = () => {
  return 'Munich';
};

const dateOfBirth = '12.01.1982';

exports.getName = getName;
exports.getLocation = getLocation;
exports.dob = dateOfBirth;

```

index.js:

```js
const user = require('./user');
console.log(
  `${user.getName()} lives in ${user.getLocation()} and was born on ${user.dob}.`
);

```

## Variations in syntax

```js
exports.getName = () => {
  return 'Jim';
};

exports.getLocation = () => {
  return 'Munich';
};

exports.dob = '12.01.1982';

```

index:

```js
const { getName, dob } = require('./user');
console.log(
  `${getName()} was born on ${dob}.`
);
```

## exporting default value:

```js
class User {
  constructor(name, age, email) {
    this.name = name;
    this.age = age;
    this.email = email;
  }

  getUserStats() {
    return `
      Name: ${this.name}
      Age: ${this.age}
      Email: ${this.email}
    `;
  }
}

module.exports = User;
```
index.js:

```js
const User = require('./user');
const jim = new User('Jim', 37, 'jim@example.com');

console.log(jim.getUserStats());

```

Output:

```js
Name: Jim
Age: 37
Email: jim@example.com
```

## Sources

Hibbard, J. (2020, June 17). Understanding module.exports and exports in Node.js. Retrieved June 25, 2020, from https://www.sitepoint.com/understanding-module-exports-exports-node-js/