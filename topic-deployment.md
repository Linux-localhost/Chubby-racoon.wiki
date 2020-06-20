# Deployment research

I started out with watching this video by [The Coding Train](https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=20) about Web Application Deployment using either **Glitch** or **Heroku**. The video was very informative and explained the differences between the two deploy methods. 

Seeing how he used **Glitch** was pretty interesting. You could use Glitch as an in browser code editor, share your projects with others and it looks inviting too. It's very useful to start writing your project when you're just starting and then deploying it too.
However, since we're working as a team of it would not be useful to code inside Glitch. 

**Heroku** has its own CLI, so deploying and creating the app using the CLI is possible. It's a container-based cloud Platform as a Service (PaaS). Developers use Heroku to deploy, manage and scale modern apps. I believed that it had a nice and clear interface and explanation of how to install and use it. 

**DigitalOcean** had a nice website and showed what it did, a cloud based program but I couldn't really find out what it was, especially if I didn't know about deploying before. There was some explanation but it had some pretty difficult words for me to understand, like preconfigured 1-Click Apps, LAMP, Docker, terms I didn't know. This made me think it was a bit to advanced for what I needed to achieve.
Also I would have to pay to use it.  

After looking at these three methods I decided Heroku was the best fit for me. I also asked my teammates and Heroku was something they both knew about, so if I had a problem they would be able to help me fix it.

>The Coding Train. (2019). 3.5 Web Application Deployment (Glitch and Heroku) - Working with Data and APIs in JavaScript [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=20

>Andriana, R. (2019, 1 juni). A quick guide on how to deploy your first Node.js app. Geraadpleegd op 15 juni 2020, van https://medium.com/swlh/quick-nodejs-deploy-guide-dbe836811c3e

>DigitalOcean – The developer cloud. (z.d.). Geraadpleegd op 15 juni 2020, van https://www.digitalocean.com/

>Cloud Application Platform | Heroku. (2020, 18 juni). Geraadpleegd op 15 juni 2020, van https://www.heroku.com/

>Glitch: The friendly community where everyone builds the web. (z.d.). Geraadpleegd op 15 juni 2020, van https://glitch.com/

# Installing Heroku 

To install Heroku I stayed at The Coding Train's video. He had a simple and visual explanation of how to install Heroku in the CLI. I also looked at the documentation that Heroku provided for their users. With some simple steps I had Heroku installed and connected to the github code. I created a Heroku account and logged in with the CLI. I checked the remotes and started adding the code to Heroku with `git push heroku master`. 

This was all very easy to do and eventually it gave me a link to our app. However when it did not work I used `heroku logs --tail` to check for errors and did get an error at this step. _The H10 error._ 

I tried deciphering this error but it was a lot of text mixed together and I didn't know where to look. 
I asked my team, Rowin replied and told me some things I could try to change. I changed the script in the package.json multiple times, eventually figuring out it had to be: `"scripts": {`
   `"start": "node index.js"`
} and I added the Config Vars to Heroku on my account. This took about an hour and after finding an article about the H10 error we figured out that we also had to add an engine in the package.json: `"engines": {`
   `"node": "12.11.1"`
   `}` 

But this still did not work, Rowin told me I had to allow access from everywhere in MongoDB, otherwise Heroku could not access my database. This fixed the problem and the app was online!

> Eagles, L. (2020, 29 april). Causes of Heroku H10-App Crashed Error And How To Solve Them. Geraadpleegd op 15 juni 2020, van https://dev.to/lawrence_eagles/causes-of-heroku-h10-app-crashed-error-and-how-to-solve-them-3jnl#:%7E:text=This%20error%20is%20thrown%20if,App%20crashed%20error%20code%20message.

