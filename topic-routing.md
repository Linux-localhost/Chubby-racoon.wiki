## Keep files seperate to have a cleaner environment


To keep our files seperate we use router, router allows us to make diffrent routes wich are stored in diffrent files,
router.js:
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

Now we can connect our router to our app with:

```js
app.use(require('./routes/router'));
```