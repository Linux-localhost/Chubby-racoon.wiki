## Password Hashing

### The purpose of hashing

Hashing passwords will protect it from attacks from inside, Hashing makes it a lot harder for someone to crack our passwords,
for example, the string 'hey' becomes '$2b$10$rh8HVb2fHEXjZgyen17/Xe8qVOmvtdcgHQo6xc6hzvBu3rG1T7QAm'.

## Diffent hashing tools:
[scrypt](https://www.npmjs.com/package/scrypt)

[cryptr](https://www.npmjs.com/package/cryptr)

[crypto-js](https://www.npmjs.com/package/crypto-js)

[bcrypt](https://www.npmjs.com/package/bcrypt)



## scrypt

Scrypt is an advanced crypto library used mainly for key derivation, In cryptography, a key derivation function (KDF) is a cryptographic hash function that derives one or more secret keys from a secret value such as a master key, a password, or a passphrase using a pseudorandom function. KDFs can be used to stretch keys into longer keys or to obtain keys of a required format, such as converting a group element that is the result of a Diffie–Hellman key exchange into a symmetric key for use with AES. Keyed cryptographic hash functions are popular examples of pseudorandom functions used for key derivation.

## install from NPM
```
npm install scrypt
````
## Testing
To test, go to the folder where scrypt was installed, and type:
```
npm test
```

## Hash | kdf | verifyKdf

```js
scrypt.hashSync
scrypt.hash(key, paramsObject, output_length, salt, function(err, obj){})
```

KDF:

```js
//Synchronous example that will output in hexidecimal encoding
var kdfResult = scrypt.kdfSync(key, scryptParameters); //should be wrapped in try catch, but leaving it out for brevity
console.log("Synchronous result: "+kdfResult.toString("hex"));
```

VerifyKdf:

```js
var kdfResult = scrypt.kdfSync("password", scryptParameters);
//Synchronous
scrypt.verifyKdfSync(kdfResult, "password"); // returns true
scrypt.verifyKdfSync(kdfResult, "incorrect password"); // returns false
```

Hashing:

```js
var key = new Buffer("");
 
//Synchronous
var result = scrypt.hashSync(key,{"N":16,"r":1,"p":1},64,"");
console.log(result.toString("hex"));

```


```
* key - [REQUIRED] - a string (or buffer) representing the key (password) that is to be checked.
* paramsObject - [REQUIRED] - parameters to control scrypt hashing (see params above).
* output_length - [REQUIRED] - the length of the resulting hashed output.
* salt - [REQUIRED] - a string (or buffer) used for salt. The string (or buffer) can be empty.
* callback_function - [OPTIONAL] - not applicable to synchronous function. If present in an async function, then it will be treated as a normal async callback. If not present, * a Promise will be returned if ES6 promises are available. If not present and ES6 promises are not present, a SyntaxError will be thrown.
```

### Why use scypt?
This is is a quote taken from a comment in hacker news:

> Passwords hashed with scrypt with sufficiently-high strength values (there are 3 tweakable input numbers) are fundamentally impervious to being cracked. I use the word "fundamental" in the literal sense, here; even if you had the resources of a large country, you would not be able to design any hardware (whether it be GPU hardware, custom-designed hardware, or otherwise) which could crack these hashes. Ever. (For sufficiently-small definitions of "ever". At the very least "within your lifetime"; probably far longer.)


## cryptr

cryptr is a simple aes-256-gcm encrypt and decrypt module for node.js
It is for doing simple encryption of values UTF-8 strings that need to be decrypted at a later time.
If you require anything more than that you probably want to use something more advanced or crypto directly.

## install

```js
npm install cryptr
```

Usage:

```js
const Cryptr = require('cryptr');
const cryptr = new Cryptr('myTotalySecretKey');
 
const encryptedString = cryptr.encrypt('bacon');
const decryptedString = cryptr.decrypt(encryptedString);
 
console.log(encryptedString); // e7b75a472b65bc4a42e7b3f78833a4d00040beba796062bf7c13d9533b149e5ec3784813dc20348fdf248d28a2982df85b83d1109623bce45f08238f6ea9bd9bb5f406427b2a40f969802635b8907a0a57944f2c12f334bd081d5143a357c173a611e1b64a
console.log(decryptedString); // bacon
```
Note:
> DO NOT USE THIS MODULE FOR ENCRYPTING PASSWORDS! Passwords should be a one-way hash. Use bcrypt for that.


## crypto-js

## install

```
NPM install crypto-js
```
Encryption:

```js
var CryptoJS = require("crypto-js");
 
// Encrypt
var ciphertext = CryptoJS.AES.encrypt('my message', 'secret key 123').toString();
```

Decryption:

```js
var bytes  = CryptoJS.AES.decrypt(ciphertext, 'secret key 123');
var originalText = bytes.toString(CryptoJS.enc.Utf8);
```

Object encryption:

```js
var data = [{id: 1}, {id: 2}]
 
// Encrypt
var ciphertext = CryptoJS.AES.encrypt(JSON.stringify(data), 'secret key 123').toString();
 
// Decrypt
var bytes  = CryptoJS.AES.decrypt(ciphertext, 'secret key 123');
var decryptedData = JSON.parse(bytes.toString(CryptoJS.enc.Utf8));
 
console.log(decryptedData); // [{id: 1}, {id: 2}]
```

Diffrent modules to encrypt:

* crypto-js/md5
* crypto-js/sha1
* crypto-js/sha256
* crypto-js/sha224
* crypto-js/sha512
* crypto-js/sha384
* crypto-js/sha3
* crypto-js/ripemd160

For a full list, you can visit [This page](https://www.npmjs.com/package/crypto-js) 


### What hashing method do we use?

As password hashing function we use 'bcrypt. bcrypt is a password-hashing function designed by [Niels Provos](https://en.wikipedia.org/wiki/Niels_Provos) and David Mazières, based on the Blowfish cipher and presented at USENIX in 1999. Besides incorporating a salt to protect against rainbow table attacks, bcrypt is an adaptive function: over time, the iteration count can be increased to make it slower, so it remains resistant to brute-force search attacks even with increasing computation power. The bcrypt function is the default password hash algorithm for OpenBSD and other systems including some Linux distributions such as SUSE Linux. There are implementations of bcrypt for C, C++, C#, Elixir, Go, Java, JavaScript, Perl, PHP, Python, Ruby, and other languages. 

## Why bcrypt?

While doing my research I found out that there were different tutorial videos s/guides on the internet for bcrypt, the other ones were a bit hard to understand or they had a complex guide on how to use it. So I picked bcrypt because it is easy to use and I could follow the guides for research. Scypt is a safe hashing method but really complex with KDF, this implementation would require more research and our app is safer with just bcrypt.


### How can we use bcrypt?

#### install

First, we need to make sure that we follow the steps below:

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

With "salt round" they actually mean the cost factor. The cost factor controls how much time is needed to calculate a single BCrypt hash. The higher the cost factor, the more hashing rounds are done. Increasing the cost factor by 1 double the necessary time. The more time is necessary, the more difficult is brute-forcing.
```
rounds=8 : ~40 hashes/sec
rounds=9 : ~20 hashes/sec
rounds=10: ~10 hashes/sec
rounds=11: ~5  hashes/sec
rounds=12: 2-3 hashes/sec
rounds=13: ~1 sec/hash
rounds=14: ~1.5 sec/hash
rounds=15: ~3 sec/hash
rounds=25: ~1 hour/hash
rounds=31: 2-3 days/hash
```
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
As we can see we use password hash as our variable to store it into our insert database query this allows us to Hash the giving plain text into a hashed one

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

cryptr, cryptr. (2020, April 2). npm: cryptr. Retrieved June 25, 2020, from https://www.npmjs.com/package/cryptr

npm: crypto-js. (2020, February 12). Retrieved June 25, 2020, from https://www.npmjs.com/package/crypto-js

npm: scrypt. (2016, May 1). Retrieved June 25, 2020, from https://www.npmjs.com/package/scrypt

Vincent Lab. (2019, September 26). Hashing passwords in Node.js. Retrieved June 25, 2020, from https://www.youtube.com/watch?v=0vazJyRps3U

What are Salt Rounds and how are Salts stored in Bcrypt? (2017, October 11). Retrieved June 25, 2020, from https://stackoverflow.com/questions/46693430/what-are-salt-rounds-and-how-are-salts-stored-in-bcrypt

Wikipedia contributors. (2020a, June 13). Bcrypt. Retrieved June 25, 2020, from https://en.wikipedia.org/wiki/Bcrypt

Wikipedia contributors. (2020b, June 15). Key derivation function. Retrieved June 25, 2020, from https://en.wikipedia.org/wiki/Key_derivation_function
