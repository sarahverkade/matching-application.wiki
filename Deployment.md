## What is deployment
Deployment in software means that you make your application accassible online. This can be done by using your own server or a cloud hoisting service like Digital Ocean and Heroku. 

## Deployment options 
To deploy my application I looked at Digital Ocean and Heroku. I used Digitial Ocean a long time ago to hoist my portfolio website but that account has expired and so has my droplet. I never heard of Heroku before so I did some research and found compared it with Digital Ocean. Here is what I found:

### Heroku 
- free to use
- easier to use
- platform PaaS
- no private server

### Digital Ocean
- payed service
- more advanced
- more options and features 
- platform IaaS
- private server

### What is PaaS & IaaS?
AaS stands for As-A-Service. PaaS means: Platform as a service. IaaS means Infrastructure as a service. The difference between these two is that with IaaS you rent an empty private virtual server and you are flexible in how you design that space. The downside is that your are also responsible when something goes wrong and you need to have some technical skills to understand how to use it. 
With PaaS you don't have a private virtual server that you can design how you like but the upside is that you don't need much technical skills to use it.

## What I chose and why
After comparing Digital Ocean with Heroku, I decided to use Heroku because it is easy and fast and it costs no money. 

## what I did to deploy
To deploy my app with Heroku I had to make an Heroku account and install a Heroku git repository. Using the command ``` heroku login ``` I could login to my repository and push my code to the heroku platform. I also had to make a Procfile to store the run script for Heroku. I used ``` touch Procfile ``` and added ``` web: nodemon index.js ```

My app is now deployed. Visit https://sarah-blok-tech.herokuapp.com/ to view the app. 


## Sources

https://www.heroku.com/
https://www.digitalocean.com/