I never really understood the concept of clean code until I had to review someone else their code. It's way more easy to read code if the right words are used voor variables so I can easily see what those variables store. Also writing comments makes it easier to understand what code does. After reading the documentation of Martin Fowler I changed some of my code and removed some dead code that I commented out. Below are some examples of my changes:

### Dead code
Dead code is code that has no function or meaning anymore. In my case I had a lot of code commented out from when I was trying out some code. 
Since I am not using it and it looks sloppy, I deleted the code.<br>Here is an example of my css code before:<br>
<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/badCode.png" width="300"><br>

Here is an example of my css code after.<br>
<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/cleanCode.png" width="300px">
<br>

I also had some code commented out in my index.js from when I was trying out some functions. I deleted that code. Here is an example of the code in my index.js file before. 
```
// ========================
// User Login (kan niet zonder sessions & authentication godverdomme)
// ========================

/* 
app.post("/login", async (req, res) =>{
  const signIn = {
    email: req.body.email,
    password: req.body.password,
  };
  const registered = db.collection("users").findOne({_id: "10"});
  if (signIn) {
    await registered;
  }  
  if (signIn == registered ) {
    res.redirect("/profile");
    console.log("user exists");
  } else {
    res.redirect("/register");
    console.log("does not exists");
  }
});
*/
```

Pardon my french. After a lot of trial and error I came to the conclusion that this function won't work so I deleted it.


### Comments
Comments make it easier to understand what code does. For others who review my code but also for myself. I used comments for pieces of code that I thought need some explanation. Below is an example of a comment to explain what my middleware does.

<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/comments.png" width="300px">

### Avoid mental mapping
I used const to declare variables because the values in my functions don't need to change. To make my code cleaner I tried to give my variables semantic meaning. Below is an example of a const in my code: 

<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/vars.png" width="300px">


### Error handlers 
If an error accures I want to see it so I can do something about it. I used an error handler in my main function when connecting to the database:

```
 } catch (e) {
      console.error(e);
  } 
```

