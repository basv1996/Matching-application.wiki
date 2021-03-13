# My strategy
My Git strategy is to commit my changes if I fixed something in my code and it works. There is no need into pushing something to github when I have a broken component in my app. So I commit my changes and I'll push the changes at the end of the week.

# 7 Rules for Git commit messages  
1. Seperate subject from body with a blank line  
2. Limit the subject line to 50 characters
3. Capatalize the subject line
4. Do not send the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain *what* and *why* vs *how*


# GIT
```
Start a git project in a folder: git init  
Check folder status: git status  
Add a file: git add <filename> or git add . (git add all)  
committing changes: git commit -m "message"  
Checking if there are any changes: git diff
```
# commiting and connecting to git
```
Connecting with github: git remote add origin <url from github.git>  
Een respo lokaal binnen halen: git clone <url from github.git>  
Pushing from local folder to github: git push origin master
```

# Updating and merching
```
Lokale repo update: git pull  
Branch samenvoegen met actieve branch: git merge <branch>  
bestanden opnieuw toevoegen aan lokale repo: git add <filename>  
aangepaste code bekijken: git diff <source_branch> <target_branch>  
```

# CLI commands
```
New folder: mkdir <foldername>  
Go to folder: cd <foldername>  
show items in the folder: ls  
show everything in the folder: ls -a  
Print working directory: pwd  
Create a file: touch <fileName>  
Remove: rm  
Move: mv  
Copy: cp  

```


# Bronnen
* Dudler, R. (z.d.). Git - een simpele uitleg - no deep shit! Geraadpleegd op 11 februari 2021, van https://rogerdudler.github.io/git-guide/index.nl.html  
* Adding an existing project to GitHub using the command line - GitHub Docs. (z.d.). Geraadpleegd op 11 februari 2021, van https://docs.github.com/en/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line  
* Beams, C. (2021, 27 januari). How to Write a Git Commit Message. Geraadpleegd op 11 februari 2021, van https://chris.beams.io/posts/git-commit/
