### What tha Git?

Git is a Version Control System (VSC) that lets me manage and keep track of my source code history. Git takes snapshots of changes I made in files and saves versions of files whenever I stage or commit that change. This means that if I made a change but I would like to undo that change and go back to the previous state of my file, I can do so without writing my code over and over again. It is also very useful when you want to track progress and changes of a file. Git has 3 main states:<br><br>
**1. Modified**<br>
This state means that changes to a file has been made but not yet been officially added to the main file version (not yet been committed).<br><br>
**2. Staged**<br>
The staging area is where git stages a change that I made in a version of my file that I will later want to commit.
<br>  
**3. Committed**<br>
A commit is done when I am ready to add the changes I staged, to my main working file or directory.

### Branching
with Git I can also push my code to branches. In a nutshell branches are subdirectories of the main directory. Subdirectories are very useful especially when working in a team. Let's say I'm working in a team and everyone is working in the same directory, adding different code and making changes. If everyone would commit and push there changes to the same directory, conflicts will accure and pieces of code will be overwritten. When working in my own branch I can commit and push my changes to my own branch. Before merging my branch into the main branch, I can open a pull request in Github to merge my changes to the main branch. 

Ok now that I kinda know what git is, it is time to think of how I'm going to use it for my project.

### Git strategy
**Commits**<br>
Before committing anything I will first check what changes I have made with the command 'git status'. When changes have been made that I want to commit I need to do so before closing down my text editor so that no changes will be lost. I will also wright clear commit messages so that I have a record of the changes I have made. After I committed I wil check the status again by running 'git status'.

**Terminal commands**<br>
- Checking for any changes:<br>
`git status` <br>
- Staging changes in a specific file:<br>
`git add [file]`<br>
- Staging all changes:<br>
`git add *`<br>
- Permanently record a snapshot of the file in the version history:<br>
`git commit -m "my commit message"`<br>
- Commit all files I have changed and want to save permanently:<br>
`git commit -a`<br>
- Pushing all changes to my main branch:<br>
`git push origin main`

**Branching**<br>
Because I will be the only one working on my feature, I decided not to use any branches besides the main branch. 




