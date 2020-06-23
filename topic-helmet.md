# Topic - Use Helmet to set HTTP headers
_Mike Hovenier | Tech-4_

## What is Helmet
Helmet is a package that helps you secure your Express apps by setting various HTTP headers.
It's a collection of 11 middle-ware functions to help set some HTTP response headers. This will help to protect your application, like they said: It's not a silver bullet, but it can help! These protections are against hackers or people that try to break in information that should not be able to see or get access to. Hackers will most of the time try to cross-site scripting (XSS), they will try to get access to your JavaScript so they know where your database is and what type of information you are saving. What we mean by header is that its just like in HTML the header, so the metadata, so that means your language, author, description and stuff like that.

## Install
To install Helmet in the express app: 
`npm install helmet --save`
This will install Helmet and add it to your packages. 

I used the following code and pasted it at the top of the JavaScript file so the Helmet package can be used. Express also needs to be declared. 
```
const express = require('express');
const helmet = require('helmet');

const app = express();

app.use(helmet());
```

## Modules of Helmet

List with middleware functions (modules):
Not all Helmet modules will be implemented directly, here is a list. 

| Modules                      | What is it?                                       | Default | Included for project | 
|:-----------------------------|:--------------------------------------------------|:--------|:---------------------|
| contentSecurityPolicy        | for setting Content Security                      | No      | Yes
| dnsPrefetchControl           | controls browser DNS prefetching                  | Yes     | No
| expectCt                     | for handling Certificate Transparency             | No      | No
| frameguard                   | to prevent clickjacking                           | Yes     | Yes
| hidePoweredBy                | to remove the X-Powered-By header                 | Yes     | Yes
| hsts                         | for HTTP Strict Transport Security                | Yes     | Yes
| ieNoOpen                     | sets X-Download-Options for IE8+                  | Yes     | No
| noSniff                      | to keep clients from sniffing the MIME type       | Yes     | Yes
| premittedCrossDomainPolicies | for handling Adobe products' crossdomain requests | No      | ?
| referrerPolicy               | to hide the Referer header                        | No      | No
| xssFilter                    | adds some small XSS protections                   | Yes     | No

To use one of these modules, you need to call them like so:
```
app.use(helmet.modulename());
```
Some of these are allready on by default, so if you call them if they are allready on, they will turn off. 

### contentSecurityPolicy 
This will protect against dangerous injections for your JavaScript, CSS or plugins.
Its hard for a browser to know what JavaScript file is the real one, and what is used to attack the application. What you can do is if your internal application doesn't load to external resources, you can add this:
'''
content-Security-Policy: default-src 'self';
'''
What this does is that if you are trying to run your JavaScript file in the browser, it will work, but if someone else tries do this, he can't. Because you sometimes have external information like Bootstrap you want that also to go through you can do: 'content-Security-Policy: default-src 'self'; style-src 'self' websitelinkofstylesource.com' What this will do is that that link is now white-listed. White-list is basically a list with all the allowing, there is also something like a blacklist (ban list). So it will look something like this.

```
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    styleSrc: ["'self'", 'websitelinkofstylesource.com']
  }
}))
```

### dnsPrefetchControl
If you are visiting an url it will connect to an ip-adress. This called DNS. Browsers can start these DNS requests before the user even clicks on the link or load the resource from somewhere. This improves the overall performance, but when the user clicks the link, but has privacy implications for the user. It can get viewed as the user visited the page even tho he didn't. Not all browsers are using this DNS prefetching so most browsers ignore this header.

To turn it off:
```
app.use(helmet.dnsPrefetchControl)
```
If a browser doens't support dnsPrefetchingControl, it will still do nohting. 

To inlcude the header type the following:
```
app.use(dunsPrefetchControl({ allow: true }))
```

### expectCt
Certificate Transparency (CT) is a system of google that keeps browser certificate in a secured public system. It's turned off by default, to turn it on:
```
app.use(expectCt({ maxAge: 123 }));
```

### frameGuard
frameGuard is to protect your browser against clickjacking. Clickjacking is a way of making clicks happen on a website, the customer isn't realizing it and reveals information that hackers want. It's a way of tricking you, you think you click on something but actually, all behind that you are clicking on something else.

So what frameguard can do is that your website can't be put in a iframe, so can't trick you in that way. You can do do that by `X-Frame-Options`. 
You can deny iframes or prevent people from using it.
`X-Frame-Options: DENY` will prevent anyone from putting this page in an iframe.
`X-Frame-Options: SAMEORGIN` will prevent anyone from putting this page in an iframe except yourself. 
frameGuard is by default on. 
To use it frameGuard you can type: 
```
app.use(frameguard({ action: 'deny' }));
```
or
```
app.use(frameguard({ action: 'sameorigin' }));
```
or
```
app.use(frameguard( {
    action: 'allow-from',
    domain: 'websitelink.com'
}))
```

### hidePowerdBy
You are hiding some stuff in your header so its harder to attack your website. If they know what you are using its easier for them where to break through your website. The fix here is to simply remove your header. It's not waterproof, but you are making it harder for them. You can even fake your header to put the hacker of track. 
To implement this use:
```
app.use(hidePoweredBy());
```
To disable:
```
app.disable('x-powered-by');
```

### hsts
This prevents the header to go to HTTP instead of HTTPS, the difference between those to is that HTTPS is more secured then HTTP is. So what hsts does is that only can vist your site with HTTPS and not with HTTP. After 60 days it can visit by HTTP. To do this you can use:
```
const sixtyDaysInSeconds = 5184000 // 60 days
app.use(helmet.hsts({
  maxAge: sixtyDaysInSeconds
}))
```

### ieNoOpen
`X-Download-Options` will avoid that internet explorer is executing downloads in your site’s context. Some web applications will serve untrusted HTML for download. For example, you could allow users to upload and download HTML files. By old versions of internet explorer you were able to download random stuff without noticing, with other words, not secured. To implement it, use:
```
app.use(helmet.ieNoOpen())
```

### noSniff
Don’t Sniff Mimetype helps prevent browsers from trying to guess “sniff” the MIME type, which can have security implications. MIME types will recognize what kind of type the file is. So `image.png` is a png, `script.js` is a JavaScript file. So what hackers will try to do is changing those content-types so the server starts putting out different content. The nastiest attack is called Rosetta Flash, which allows someone to load a malicious Flash plugin instead of data! To avoid this more unlikely to happen is:
```
app.use(helmet.noSniff())
```
So what the X-Content-Type-Options header now will do is to not sniff in MIME types. So it will block all the unknown recourses and only trust what the server says. 

### premittedCrossDomainPolicies
This will prevent that Adobe Flash or Acrobat will run on your website. By reducing the are possibilities of the attacks its harder to break through the website. Adobe Flash and Acrobat can run content from your domain. This could cause unexpected data disclosure in rare cases or extra bandwidth usage. If you don't want this to happen set the `X-Permitted-Cross-Domain-Policies: none` to none. Now Flash will not load stuff from your domain.
```
app.use(helmet.permittedCrossDomainPolicies());
```

### reffererPolicy
What reffererPolicy means is that you basically hide your browser bar. So you can't see what page your on by the browser bar. This is also a way to make it more difficult for the hackers to break through. Its not like refferePolicy will get rit of all your problems against hackers, but its a nice piece to make it more difficult. 
```
// needs to be same origin
app.use(helmet.referrerPolicy({ policy: 'same-origin' }))

// doesn't allow unsafe-urls
app.use(helmet.referrerPolicy({ policy: 'unsafe-url' }))

// both of them
app.use(helmet.referrerPolicy({
  policy: ['no-referrer', 'unsafe-url']
}))
```

### xssFilter
In case of Cross script attacks xssFilter can be useful. Cross scripts attacks can manipulate your url so you get the wrong link where hackers can get your information thats valuable for them. xssFilter doesn't protect you against XSS, but it protects against a very particular kind of XSS, there are better options. It's a pretty light Basic protection. By giving your browser a `X-XSS-Protection` header, The browser can detect, block and reflect XSS attacks. 
By including:
```
// Sets "X-XSS-Protection: 1; mode=block".
app.use(helmet.xssFilter());
```
It will try to block the XSS. On every browser these defaults are different. 

## How to test
How I tested the modules is trying to `console.log` the code. So for example: `console.log(app.use(helmet.frameguard()));`. It should say that it's true if it's being used, it will say false if it doesn't. 

For testing, I also added the extension _wappalyzer_, with the extension you can see what the framework of the website is. You want this to be hidden cause you don't want people to know which framework you are using. Also I tested the site on [Postwoman](https://postwoman.io/ "Postwoman website").

## What is XSS
Its a type leak in your security of your webapplication. Because of this people can get acess of information that should not be able to get. It's called Cross-site scripting, XSS for shot. Not CSS because of the confusing with Cascading Style Sheet. So what people hackers can do is get acess to your email, send fake emails to let you do things and whoala.  

## Included for my project. 

These are the modules I included for my project and why:
_I tried alot of them out, some weren't working or didn't seem to work, some of them worked but doesn't seem to be that useful in the end._

**contentSecurityPolicy:** Because we are using some external recourses I want to inlcude a whitelist. 
So I whitelisted the Google fonts we are using. 

**dnsPrefetchControl:** Because most browsers don't do DNS prefetching so most browsers will just ignore this header. Doesn't seem to be necessary then. 

**expectCt:** Doesn't seem to be that relevant for the project. 

**frameGuard:** Because the project isn't using iframes and don't want to get by clickjacked, frameGuard is implemented in the project. You don't to click on the like button and getting clickedjacked. I tested this by console.logging: `console.log(app.use(helmet.frameguard()));`. It stated true so it should work, I also tried to test it by implementing an iframe.

**Demonstration:**
![Example TheRelationShip](images/helmet-frameguard.png "Example TheRelationShip")

**hidePowerdBy:** Its a pretty simple implementation and also it can do the trick against a hacker that tries to attack your website. I tested this is by console.loggging: `console.log(app.disable('x-powered-by'));`.

**hsts:** Because its very easy to implement and it can give users more trust in the website, Its implemented in the project.

**ieNoOpen:** Because its unlikely and also not alot of the dating-app users will use internet explorer, its not worthy to include for the project. 

**noSniff:** The project isn't really using sources from the server, only the paths but not the files. So I don't think its necessary to implement in the project.

**premittedCrossDomainPolicies:** Doesn't seem to be that relevant for the project.

**referrerPolicy:** Because its sometimes pretty useful to know exactly where you are on the website by looking in to the browser bar, its not implemented in the project. Also I don't think this will help by a lot.  

**xssFilter:** xssFilter will not do alot but by searching your website on Google it can be helpful. Because I can't really test if it will work I decided to not implement it in the project. 

## Source

Acunetix. (2020, March 16). What is Cross-site Scripting and How Can You Fix it? Retrieved June 14, 2020, from https://www.acunetix.com/websitesecurity/cross-site-scripting/

Baldwin, A. (n.d.). Helmet. Retrieved June 14, 2020, from https://helmetjs.github.io/

expressjs. (n.d.). Security Best Practices for Express in Production. Retrieved June 14, 2020, from https://expressjs.com/en/advanced/best-practice-security.html#use-helmet

H. (n.d.-b). helmetjs/hide-powered-by. Retrieved June 17, 2020, from https://github.com/helmetjs/hide-powered-by

Hahn, E. (n.d.). helmetjs/helmet. Retrieved June 14, 2020, from https://github.com/helmetjs/helmet

It, F. (2012, May 8). MIME Sniffing: feature or vulnerability? Retrieved June 15, 2020, from https://blog.fox-it.com/2012/05/08/mime-sniffing-feature-or-vulnerability/

Jackson, B. (2016, September 16). What is the Difference Between HTTP and HTTPS? Retrieved June 15, 2020, from https://www.keycdn.com/blog/difference-between-http-and-https#:%7E:text=HTTP%20is%20unsecured%20while%20HTTPS,is%20signed%20by%20a%20CA.

Wikipedia contributors. (2020a, April 20). Clickjacking. Retrieved June 15, 2020, from https://en.wikipedia.org/wiki/Clickjacking

Wikipedia contributors. (2020, June 4). Cross-site scripting. Retrieved June 14, 2020, from https://en.wikipedia.org/wiki/Cross-site_scripting
