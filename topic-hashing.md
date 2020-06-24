## Password Hashing

### The purpose of hashing

Hashing passwords will protect it from attacks from inside, Hashing makes it a lot harder for someone to crack our passwords,
for example : the string 'hey' becomes '$2b$10$rh8HVb2fHEXjZgyen17/Xe8qVOmvtdcgHQo6xc6hzvBu3rG1T7QAm'.

### What hashing method do we use?

As password hashing function we use 'bcrypt. bcrypt is a password-hashing function designed by [Niels Provos](https://en.wikipedia.org/wiki/Niels_Provos) and David Mazières, based on the Blowfish cipher and presented at USENIX in 1999. Besides incorporating a salt to protect against rainbow table attacks, bcrypt is an adaptive function: over time, the iteration count can be increased to make it slower, so it remains resistant to brute-force search attacks even with increasing computation power. The bcrypt function is the default password hash algorithm for OpenBSD and other systems including some Linux distributions such as SUSE Linux. There are implementations of bcrypt for C, C++, C#, Elixir, Go, Java, JavaScript, Perl, PHP, Python, Ruby, and other languages. 


## Diffent hashing tools:
[bitcore-mnemonic](https://www.npmjs.com/package/bitcore-mnemonic)

[cryptr](https://www.npmjs.com/package/cryptr)

[niceware](https://www.npmjs.com/package/niceware)

## Why bcrypt?

While doing my research I found out that there were different tutorial videos's/guides on the internet for bcrypt, the other ones were a bit hard to understand or they had a complex guide on how to use it. So I picked bcrypt because it is easy to use and I could follow the guides for research.


### How can we use bcrypt?

#### install

First we need to make sure that we follow the steps below:

**NPM Install**
```js
npm install bcrypt
```

**Making global variables**
```js
const bcrypt = require('bcrypt');
const saltRounds = 10;
```
### what is saltrounds?

With "salt round" they actually mean the cost factor. The cost factor controls how much time is needed to calculate a single BCrypt hash. The higher the cost factor, the more hashing rounds are done. Increasing the cost factor by 1 doubles the necessary time. The more time is necessary, the more difficult is brute-forcing. 

**How to hash our passwords?**
```js
    const passwordHash = await bcrypt.hashSync(req.body.password, saltRounds);
    const insertuser = await db.get().collection('user').insertOne({
      'username': createUsername,
      'password': passwordHash,
      'email': createEmail,
      'gender': '',
      'age': Math.floor(Math.random() * 30) + 20,
      'city': '',
      'characteristics': [],
      'picture': 'stock.png',
      'likes': [],
      'verified': false,
    });
```
As we can see we use passwordHash as our variable to store it into our insert database query this allows us to Hash the giving plain text into a hashed one

**How to compare passwords?**

```js
  const validate = await db.get().collection('user').findOne({email: username});
  const compareSalt = await bcrypt.compare(password, validate.password);

  if (!validate.verified) {
    req.flash('error', 'incorrect or account not verified');
    res.redirect('/inloggen');
  } else if (compareSalt) {
    req.session.user = validate;
    req.session.save(function(err) {
      res.redirect('/swipe');
      return;
    });
  } else {
    req.flash('error', 'incorrect or account not verified');
    res.redirect('/inloggen');
  }
});
```
With bcrypt compare we can use the decryption method, bcypt will compare the hashed password and the plain text one that is filled in by the user.

## Sources
What are Salt Rounds and how are Salts stored in Bcrypt? (2017, 11 oktober). Stack Overflow. https://stackoverflow.com/questions/46693430/what-are-salt-rounds-and-how-are-salts-stored-in-bcrypt

Vincent Lab. (2019, September 26). Hashing passwords in Node.js. Retrieved June 13, 2020, from https://www.youtube.com/watch?v=0vazJyRps3U

Wikipedia contributors. (2020, June 13). Bcrypt. Retrieved 10 June 2020, from https://en.wikipedia.org/wiki/Bcrypt
