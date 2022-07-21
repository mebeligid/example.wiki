
 # feature-<task_name> 

 
  ## Создание
```
    $ git checkout -b feature-<task_name> dev
```  
  ## Работа
  
  ## Закрытие
```
    $ git checkout dev
    $ git merge --no-ff feature-<task_name>
        (Отчёт об изменениях)
    $ git branch -d feature-<task_name>
    $ git push origin dev
```