 # hotfix-<number.version>
 
  # Создание
```
    $ git checkout -b hotfix-1.2.1 master
    $ ./bump-version.sh 1.2.1
    $ git commit -a -m "Bumped version number to 1.2.1"
``` 
  # Работа
```
    $ git commit -m "Fixed severe production problem 1"
    $ git commit -m "Fixed severe production problem 2"
``` 
  # Закрытие
```
    $ git checkout master
    $ git merge --no-ff hotfix-1.2.1
        (Отчёт об изменениях)
    $ git tag -a 1.2.1    # Вы также можете использовать флаги -s или -u <ключ>, чтобы криптографически подписать тэг.
 
    $ git checkout develop
    $ git merge --no-ff hotfix-1.2.1
        (Отчёт об изменениях)
```
    У этого правила есть одно исключение: если в данный момент существует ветвь релиза (release branch), 
	то ветвь исправления (hotfix branch) должна вливаться в неё, 
	а не в ветвь разработки (develop).
	В этом случае исправления войдут в ветвь разработки вместе со всей ветвью релиза, 
	когда та будет закрыта. 
	(Хотя, если работа в develop требует немедленного исправления бага и не может ждать, 
	пока будет завершено издание текущего релиза, 
	Вы всё же можете влить исправления (bugfix) в ветвь разработки (develop), 
	и это будет вполне безопасно).
```
    $ git branch -d hotfix-1.2.1
```