* Check that you're on master and that there are no uncommitted changes:
```bash
$ git checkout master
$ git status
```

* Create a branch locally and edit the gitignore:
```bash
$ git checkout -b secret-tunnel
$ vim .gitignore
```

* Press 'i' and then comment out the firebase ignores by adding a # symbol:
```
# firebase-service-account.json
# client/public/firebase-messaging-sw.js
```

* Press ESC -> :wq -> Enter to save
* Follow these commands to deploy and delete the deployment branch:
```bash
$ git add .
$ git commit -am "tracking hidden files for deployment"
$ git push heroku secret-tunnel:master
$ git checkout master
$ git branch -D secret-tunnel
```

* You'll have to manually re-add firebase-service-account.json and client/public/firebase-messaging-sw.js to your working directory.