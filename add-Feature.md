
 # feature-<task_name> 

 
 
  ## Создание
  
  ```
    $ git checkout -b feature-#task_name dev
    $ git commit -m "new brench feature-#task_name"
    $ git push origin feature-#task_name
    
  ```
  ## Разработка
  ```
  $ git commit -m "feature-1"
  $ git commit -m "feature-2"
  ...
  ```
  ## Закрытие
  ```
    $ git checkout dev
    $ git merge --no-ff feature-#task_name
        (Отчёт об изменениях)
    $ git branch -d feature-#task_name
    $ git push origin dev
    $ git push origin -d feature-#task_name
  ```
  