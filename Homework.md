## Как публиковать домашки

## Обозначения

 - `{NLastname}` - первая буква имени и Ваша фамилия
 - `{num}` - **номер** занятия
 - `{x}` - **номер** домашки

### 1. Создаем мастер-ветку, этот шаг выполняем ***только один раз***

Клонируем репозиторий и переходим в папку **PHP**

```sh
$ git clone https://github.com/otusteamedu/PHP.git && cd PHP
```

Переходим на ветку **master**:

```sh
$ git checkout master
```

Создаем свою мастер-ветку

```sh
$ git checkout -b {username}/master
```

Пушим вашу ветку в **git**

```sh
$ git push --set-upstream origin {username}/master
```

### 2. Создаем ветку с номером домашки и номером задания

Чекаут с вашей мастер-ветки:

```sh
$ git checkout -b {username}/hw{num}-{x}
```

После того, как выполнили дз, пушим

```sh
$ git push --set-upstream origin {username}/hw{num}-{x}
```

### 3. Создаем pull-request в вашу мастер-ветку и назначаем проверяющего

1. Переходим на страничку https://github.com/otusteamedu/PHP/pulls и нажимаем **(1)**

![Пример страницы](https://github.com/otusteamedu/PHP/blob/nnikitos95/homework-images/Opera%20Snapshot_2019-04-09_161224_github.com.png)

2. Выбираем ветку **(1)**, куда хотим сделать реквест и ветку **(2)**, которую хотим залить, затем нажимаем **(3)**

![Пример страницы](https://github.com/otusteamedu/PHP/blob/nnikitos95/homework-images/Opera%20Snapshot_2019-04-09_134101_github.com.png)

3. Добавляем описание, если нужно. Назначаем проверяющего **(1)** и нажимаем **(2)** 

![Пример страницы](https://github.com/otusteamedu/PHP/blob/nnikitos95/homework-images/Opera%20Snapshot_2019-04-09_134442_github.com.png)

---

### Пример

1. Создаем мастер-ветку
    ```sh
    $ git checkout -b nnikitos95/master
    ```
    
2. Пушим вашу ветку в **git**
   
   ```sh
   $ git push --set-upstream origin nnikitos95/master
   ```
   
3. Чекаут с вашей мастер-ветки:

    ```sh
    $ git checkout -b nnikitos95/hw0-0
    ```
4. После того, как выполнили дз, пушим
   
   ```sh
   $ git push --set-upstream origin nnikitos95/hw0-0
   ```
5. Создаем pull-request в вашу мастер-ветку и назначаем проверяющего