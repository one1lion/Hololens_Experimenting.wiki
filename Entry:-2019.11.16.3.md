I am very used to creating a new project in Visual Studio and using the IDE to add the solution to a source control repo on Azure DevOps.  I figured this time I would try to use the command line approach to using GitHub (instead of the Git tools in Visual Studio).  To begin with, I opened up powershell (since I am using Windows) and navigated to the folder I want to use for the local copy of this repo.  I was pretty sure I had already downloaded Git and got everything setup some time ago, so I followed the steps I somewhat remembered from my first encounter with the process (what do you know, I am also using this to learn a bit more about markdown since I only know what I have used for wiki pages in Azure DevOps repos):
  `git clone {this_repos_git_clone.git}`
Next, I created a new file to add (wth the thought that my next step would be to learn how to add it to the git ignore, followed by learning how to delete it from the repo).  After this, I googled how to check in changes with a new file.  I found https://githowto.com/pushing_a_change to get a feel for how to add files to the repo.  It showed me how to commit changes using a shared branch, which I had no idea what it meant, so instead I ran:
```powershell
git pull origin master #which did nothing since everything is already up to date 
git checkout master #which did nothing since I am already on the master branch
git add .\LearningGit.txt #the new file that I added
git commit -m "Trying a push for the first time"
git push
```
It wasn't until I started typing this that I realized, I should probably have started at the beginning of the resource I found.  So, I'm going to read through that tutorial from the top.
