# Установка Maria DB на Linux (Cent OS)

Установка Maria DB Server (по умолчанию версия 5.5, самая стабильная на данный момент):

- `sudo yum update` - обновление пакетов (рекомендуется)

- `sudo yum install mariadb-server` - непосредственно установка Maria DB

Запуск MariaDB:

- `sudo systemctl start mariadb`

- `sudo systemctl enable mariadb`

Команда для конфигурации защиты MariaDB:

- `sudo mysql_secure_installation`

## Работа с базой данных

Что насчет работы с базой данных, то тут есть 2 подхода:
- **Code first**

- **Database first**

### Code first

Для начала, _code first_ - это подход, который только определяет модель, которая будет храниться в базе данных, и класс контекста. Другими словами - сначала пишем код а далее уже мигрируем все в базу данных.

Пример:

Допустим мы хотим создать таблицу с пользователями, для этого нам нужны такие параметры, как:
- Id
- Username
- UserPassword
- и т.д!

Примеры кода:<br/>
![alt text](https://sun9-48.userapi.com/impg/agcRKEGToDrsxGs8zmnJV2hieWTeFUvovBQ_9g/iQIqRL4Y8_U.jpg?size=913x337&quality=96&sign=02c2631bb00a880c89758a17c4fc37a6&type=album) <br/>
(Для копирования:)

`public string Username { get; set; } = null!;`<br/>
`public Level UserLevel { get; set; } = null!;`<br/>
`public List<Achievement> UserAchievement { get; set; } = null!;`<br/>
`public string UserPicture { get; set; } = null!;`<br/>
`public string UserPassword { get; set; } = null!;`<br/>
`public string UserHash { get; set; } = null!;`<br/>
`public DateTime UserLastActivity { get; set; }`<br/>
`public bool UserVkAuth { get; set; }`<br/>

Выше описанный код называется **МОДЕЛЬЮ**. Данная модель будет использоваться для миграции в БД, либо для использования CRUD _(Create. Read. Update. Delete)_

Для того, чтобы все это добавилось в базу данных, нужно совершить пару действий:

- Установить пакеты `Microsoft.EntityFrameworkCore`, Microsoft.EntityFrameworkCore.MySql

- Создать DbContext (Желательно использовать фабрику DbContext) 

- Подключить БД к коду. 

- Мигрировать все

(P.S Примерно так должен выглядеть DbContext)<br/>
![alt text](https://sun9-6.userapi.com/impg/TIW9uZKLqsUzIBGejm9aTYEeFngmwQNvNRLUDQ/xKB8YpMjV7I.jpg?size=756x493&quality=96&sign=92a20624a38b5ab7371f1089a1104395&type=album)

(Миграция производиться следующим образом:)

- Устанавливаем dotnet-ef. Можно как через nuget, так и через консоль разработчика (dotnet tool install --global dotnet-ef)

- Переходим в каталог проекта, и пишем dotnet-ef migrations add 'Имя миграции'

- После миграции, пишем dotnet database update, чтобы обновить базу данных.

### Database first

Здесь все очень просто. Вам нужно подключиться к базе данных через терминал Linux (mysql -u root -p), и оттуда уже и работать.
Допустим, захотите создать таблицу с книгами, тогда вам нужно сформировать запрос:<br/>
`CREATE TABLE book (`<br/>
    `book_id INT PRIMARY KEY IDENTITY,`<br/>
    `title VARCHAR(50),`<br/>
    `author VARCHAR(30),`<br/>
    `price DECIMAL(8, 2),`<br/>
    `amount INT`<br/>
`);`<br/>

## Прочие команды:

- `sudo systemctl status mariadb` - Узнать статус работы



