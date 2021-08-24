## Template engines 

### What is it?
A template engine replaces static html code into real dynamic values. For example if a user wants to login to the app but there are 100 different users than with static html you would have to make a 100 html files. That is crazy and would not work. Instead with a template file i can build an html template and specify a variable that at runtime will be replaced with the actual values of that user. 

### My research on templates
I did some research on pug and ejs because these are the templates also referred to in the weekly assignments. I found pug a bit weird because it uses handlebars and because i think it would take me lot of time to master it, i chose to use EJS as my template engine. 

### What EJS and why I chose it
EJS is nothing more than embedded javascript for html. EJS uses some simple script tags that makes it possible to include javascript in my html files. I used the [official documentation](https://ejs.co/) of ejs as a guideline. Since JavaScript is not new to me it seemed easier to use than pug. I installed ejs using npm install via Cli. In my directory i made a folder 'views' where i put all the html templates. I made a html template for my footer and head to include in other html pages.

- Partial for head

<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/partialsHead.png" width="300">

- Partial for footer

<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/partialsFooter.png" width="300">

- Includes

```
<%- include('partials/head.ejs') %>
```
```
<%- include('partials/footer.ejs') %>
```

### Sources

https://ejs.co/

