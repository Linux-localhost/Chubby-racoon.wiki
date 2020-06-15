## Topic - Use Helmet to set HTTP headers
_Mike Hovenier | Tech-4_

#### What is Helmet
Helmet is a package that helps you secure your Express apps by setting various HTTP headers.
Its a collection of 11 middleware functions to help set some HTTP response headers. This will help to protect your application, like they said: It's not a silver bullet, but it can help! These protections are against hackers or people that try to break in information that should not be able to see or get acess to. Hackers will most of the time try to cross-site scripting (XSS), they will try to get acess to your Javascript so they know where your database is and what type of information you are saving. 

#### Modules of Helmet

List with middleware functions (modules):
Some of these will be set to default if you installed Helmet and iplemented it in your project. 

| Modules                      | What is it?                                       | Default | Included for project | 
|:-----------------------------|:--------------------------------------------------|:--------|:---------------------|
| contentSecurityPolicy        | for setting Content Security                      | No      | Yes
| dnsPrefetchControl           | controls browser DNS prefetching                  | Yes     |  
| expectCt                     | for handling Certificate Transparency             | No      |
| frameguard                   | to prevent clickjacking                           | Yes     |
| hidePoweredBy                | to remove the X-Powered-By header                 | Yes     |
| hsts                         | for HTTP Strict Transport Security                | Yes     |
| ieNoOpen                     | sets X-Download-Options for IE8+                  | Yes     |
| noSniff                      | to keep clients from sniffing the MIME type       | Yes     |
| premittedCrossDomainPolicies | for handling Adobe products' crossdomain requests | No      |
| referrerPolicy               | to hide the Referer header                        | No      |
| xssFilter                    | adds some small XSS protections                   | Yes     |

To use one of these modules, you need to call them like so:
```
app.use(helmet.modulename());
```
Some of these are allready on by default, so if you call them if they are allready on, they will turn off. 

* **contentSecurityPolicy:** This will protect against dangerous injections for your Javascript, CSS or plugins. 
Its hard for a browser to know what Javascript file is the real one, and what is used to attack the application. What you can do is if your internal application doesn't load to external recourses, you can add this:
```
content-Security-Policy: default-src 'self';
```
What this does is that if you are trying to run your Javascript file in the browser, it will work, but if someone else tries do this, he can't. Because you sometimes have external information like Bootstrap you want that also to go through you can do: `content-Security-Policy: default-src 'self'; style-src 'self' websitelinkofstylesource.com` What this will do is that that link is now whitelisted. Whitelist is basically a list with all the allowing, there is also something like a blacklist (ban list). So it will look something like this. 

```
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    styleSrc: ["'self'", 'websitelinkofstylesource.com']
  }
}))
```

* **dnsPrefetchControl:** If you are visiting a url it will connect to a ip-adress. This called DNS. Browsers can start these DNS requests before the user even clicks on the link or load the recource from somewhere. This improves the overall peformance, but when the user clicks the link, but has privacy implcations for the user. It can get viewd as the user visteted the page even tho he didn't. Not all browsers are using this DNS prefetching so most browsers ignore this header. 

To turn it off:
```
app.use(helmet.dnsPrefetchControl)
```
If a browser doens't support dnsPrefetchingControl, it will still do nohting. 

To inlcude the header type the following:
```
app.use(dunsPrefetchControl({ allow: true }))
```

* **dnsPrefetchControl:** Certificate Transparency (CT) is a system of google that keeps certificate in a secured public system. 

#### What is XSS
Its a type leak in your security of your webapplication. Because of this people can get acess of information that should not be able to get. Its called Cross-site scripting, XSS for shot. Not CSS because of the confusing with Cascading Style Sheet. So what people hackers can do is get acess to your email, send fake emails to let you do things and whoala.  

#### Install
To install Helmet in the express app: 
`npm install helmet --save`
This will install Helmet and add it to your packages. 

Use the following code at the top of your Javascript file so you can use Helmet. Express also needs to be declared, but you probably allready did that for your Express app. 
```
const express = require('express');
const helmet = require('helmet');

const app = express();

app.use(helmet());
```

#### Included for my project. 
These are the modules I included for my project and why. 
**contentSecurityPolicy:** Because we are using some external recourses I want to inlcude a whitelist. 
So I whitelisted the Google fonts we are using. 

Yeahhh boiii



#### Source

Acunetix. (2020, March 16). What is Cross-site Scripting and How Can You Fix it? Retrieved June 14, 2020, from https://www.acunetix.com/websitesecurity/cross-site-scripting/

Baldwin, A. (n.d.). Helmet. Retrieved June 14, 2020, from https://helmetjs.github.io/

expressjs. (n.d.). Security Best Practices for Express in Production. Retrieved June 14, 2020, from https://expressjs.com/en/advanced/best-practice-security.html#use-helmet

Hahn, E. (n.d.). helmetjs/helmet. Retrieved June 14, 2020, from https://github.com/helmetjs/helmet

Wikipedia contributors. (2020, June 4). Cross-site scripting. Retrieved June 14, 2020, from https://en.wikipedia.org/wiki/Cross-site_scripting