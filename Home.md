Welcome to the spatial_tweet_clustering wiki!

##Working with repo


####Every time you are about to start your work:
```
git checkout master
git pull origin master
git checkout yourbranch
git merge master
<do stuff>
git add -all . [or some specific files]
git commit -m"meaningful comment"
git push origin yourbranch
```

####Every time you want to merge to master:
```
git checkout master
git pull origin master
git checkout yourbranch
git merge master
git commit ...
git checkout master
git merge yourbranch --squash
git commit -m"merged yourbranch to master on 20.04.2016 13:13:00"
```


