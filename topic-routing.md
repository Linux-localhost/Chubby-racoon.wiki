## Keep files seperate to have a cleaner environment


To keep our files seperate we use router, router allows us to make diffrent routes wich are stored in diffrent files,
router.js:
```js
require('dotenv').config();
const flash = require('express-flash');
const express = require('express');
const router = express.Router();
const bodyParser = require('body-parser');
const session = require('express-session');
const cookieParser = require('cookie-parser');


router.use(flash());
router.use(cookieParser());
router.use(bodyParser.urlencoded({
  extended: true,
}));
router.use(
    session({
      secret: process.env.SECRET,
      resave: true,
      saveUninitialized: false,
      cookie: {
        maxAge: 3600000,
      },
    }),
);

// Pages required
const homepage = require('./index');
const login = require('./log-in');
const register = require('./register');
const users = require('./users');
const swipe = require('./swipe');
const notification = require('./notification');
const verify = require('./verify');
const forgotpassword = require('./forgot-password');
const resetpassword = require('./reset-password');


// Make routes
router.use('/', homepage);
router.use('/', login);
router.use('/', register);
router.use('/', users);
router.use('/', swipe);
router.use('/', notification);
router.use('/', verify);
router.use('/', forgotpassword);
router.use('/', resetpassword);


module.exports = router;
```

inside each route file:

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