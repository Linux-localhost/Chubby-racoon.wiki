## Keep files seperate to have a cleaner environment


To keep our files seperate we use router, router allows us to make diffrent routes wich are stored in diffrent files,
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
