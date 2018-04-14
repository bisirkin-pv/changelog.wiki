# Настройки приложения
* Все настройки необходимы для начала работы хранятся в папке `config`, находящиеся на одном уровне с проектом.
* Файл настроек называется: `settings.properties`
* Необходимые начальные настройки:
```
change.log.querys=SELECT id,name,text FROM dbo.vChangeLogQuery
config.db.prod.path=./config/dbProd.properties
config.db.test.path=./config/dbTest.properties
```
# Настройки подключения к базе данных
* Файл настроек базы данных находиться по указанному пути в файле `settings.properties`
* Структура файла следующая:
```
username = sa
password = sa
class.for.name = com.microsoft.sqlserver.jdbc.SQLServerDriver
connection.url = jdbc:sqlserver://127.0.0.1;databaseName=CHANGELOG
```