# Set-up instructions (master branch)
```
wget https://raw.githubusercontent.com/GhentAnalysis/heavyNeutrino/master/setup.sh
source setup.sh
```
If you need to alter the setup chain, modify the setup.sh script. In this way, we keep the setup instructions clean, simple and stable.

# Pushing changes directly to the master branch
Suitable for small changes in one or a few specific files:
```
git add <file>
git commit -m"<comment>"
git push
```

# Making a pull request
Suitable for larger developments
```
git remote add myfork https://github.com/<user>/heavyNeutrino
git checkout -b my-new-feature
git add <file>
git commit -m"<comment>"
git push myfork
```
Go to your fork on https://github.com and initiate the pull request

# Updating your fork with the latest changes from the GhentAnalysis repository
```
git remote add ghent https://github.com/<user>/heavyNeutrino
git fetch ghent
git rebase ghent/master
git push myfork
```
