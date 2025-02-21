In Today's lab, I worked on installing a repository on docker01 from git, making changes, and making push/pull requests. I also installed it on Windows and did the same. Afterward, I created keys to make a passwordless login with a public key and a bash script. I had a few challenges, from misidentifying a lowercase "L" with a uppercase "i." My public access code from GitHub had both in it, and I thought an l was an I, as the font was identical to my password manager. I had a few other small errors, such as misspells and /'s being in the wrong place. I also did not make a docker01 file for my initial git clone so that made things weird. 

Important Git commands
```
git config user.email =  sets up the email for you git
git config user.name = sets up the username for your git. you need both of these to start push/pull

git add <File>  =  this adds a file to your next git commit
git commit - m "blah" =  this commits your changes to your github, with a message detailed in the quotes
git push <remote> =  this pushes your changes to whatever remote repository you created
git status =  lets you know what you need to do, what needs to be pushed/commited
git pull <remote> <branch> = this updates your current repo with what you have on your remote, based on the branch you specify
```
