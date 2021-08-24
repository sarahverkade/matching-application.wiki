## What are linters?

linters make it easier to scan your code on consistency. For example if you use double quotes for one string in your code and than use single quotes for other strings than that would be sloppy and inconsistent. Linters help you find those flaws by running the script command. 

### ESLint

I did some research on linters but noticed that ESLint is the most popular linter I could find in VSC code. I also used ESLint before when I used the Brackets text editor. Because I am familiar with ESLint and it is highly recommended, I chose to install ESLint in VSC code and I used the [Wes Bos repo](https://github.com/wesbos/eslint-config-wesbos) on github. Some basic rules that I prefer like using double quotes for strings are already setup. I can then modify my preferences in my eslintrc.js by setting up some rules that I want to apply when scanning my code.

<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/lintfix.png" width="300">

to run ESlint and check for inconsistency in my code I added a run script to my package.json file. 

<img src="https://github.com/sarahverkade/matching-application/blob/main/public/images/eslint.png" width="300">

### Sources

https://github.com/wesbos/eslint-config-wesbos<br>
https://eslint.org/<br>
https://www.npmjs.com/package/eslint
