 # release-<number.version>

 
  ## Создание
```
    $ git checkout -b release-1.2 dev
    # ./bump-version.sh 1.2
    # git commit -a -m "Bumped version number to 1.2"
``` 
  ## Закрытие
```
    $ git checkout master
    $ git merge --no-ff release-1.2
        (Отчёт об изменениях)
    # git push origin master
    $ git tag -a 1.2
    # git push origin 1.2
```
	#Publishing tags ----------------- $ git push <location> <tag_identifier>
	#Publishing tags all ------------- $ git push --tags
	#Deleting tags ------------------- $ git tag -d <tag_identifier>
	#Deleting tags remote repository - $ git push origin :<tag_identifier>
	                                   $ git push origin --delete <tag_identifier>
	                                   $ git push origin -d <tag_identifier>
 
    $ git checkout dev
    $ git merge --no-ff release-1.2
        (Отчёт об изменениях)
 
    $ git branch -d release-1.2
	$ git push origin -d release-1.2