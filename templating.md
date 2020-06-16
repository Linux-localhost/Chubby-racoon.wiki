## Templating

For TheRelationShip we decided to use EJS (Embedded Javascript templating), EJS is an templating enging wich is almost the same as HTML. To render data in our pages you we need to send data to the specific page. With this data we can then render the page and within that page we can call our data.

```js
        res.render('swipe.ejs', {
          data: data[index],
        });
```

The example aboves gives us a quick look at how we can render the ejs files with data.

This data is being sent to our EJS file, within that file we can call the data with:

```html
<img src="./img/photo-users/<%= data.picture %>" alt="Picture user">
 <article class="person-information">
    <h2><%= data.username %>, <%= data.age %></h2>
```

It is even possible to make loops with:

```js
<% for (var index = 0; index < data.length; index++) { %>
<h2><a href="/<%= data[index].username %>"><%= data[index].age %></a></h2>
<% } %>
```