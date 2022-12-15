### **Инструкция для запуска PostgreSQL в Docker.**

1. Установка Docker-образа PostgreSQL:
`docker pull postgres`

2. Запуск образа PostgreSQL:
`docker run --name ___ -e POSTGRES_PASSWORD=____ -p 5433:5432 postgres`

* Порт — на каком порту база данных будет работать в контейнере и какой порт на хосте можно использовать для доступа к ней в форме HOST_PORT:DOCKER_PORT.
* postgres - имя образа докера, из которого должен быть создан контейнер.

3. Подключиться к базе данных:
`docker exec -it ___(name_db_container) bash` - запустит интерактивный терминал внутри контейнера
`psql -h localhost -U postgres` - запустит PostgreSQL

### **Инструкция для запуска PgAdmin4 в Docker.**

1. Установка образа докера PgAdmin4:
`docker pull dpage/pgadmin4`

2. Запуск образа докера PgAdmin4:
`docker run -e 'PGADMIN_DEFAULT_EMAIL=_____' -e 'PGADMIN_DEFAULT_PASSWORD=_____' -p 8080:80 --name ______ dpage/pgadmin4`

* PgAdmin4 принимает две обязательные переменные среды PGADMIN_DEFAULT_EMAIL и PGADMIN_DEFAULT_PASSWORD
* Порт 80 докера привязан к порту 8080 хост-компьютера, веб-приложение будет доступно через порт 8080 с хост-компьютера.

3. Как только контейнер Docker запущен и запущен, перейти в веб-браузер и подключиться к http://localhost:8080.

### **Подключение к базе данных PostgreSQL из PgAdmin4**

1. `docker inspect _____(name_db_container)` - узнать IP-адрес базы данных PostgreSQL
2. Создать новый сервер. 
Используется IP-адрес базы данных PostgreSQL и пароль, который использовали при создании контейнера.
