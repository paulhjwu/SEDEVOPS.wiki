
***
##  Can watch the following YouTube Video, but it has assumed a database and the original table system has been created

[This Video](https://www.youtube.com/watch?v=ca-Vj6kwK7M)

## Namely, the following has been done: create the Database and original tables

- Ensure SQL Server is started: sudo service mysql start
- Use the following to create the database, as specified in the config statement, such as

> ```
> mysql://root:password@localhost/pythonflask
> ```

```
(venv) paulhjwu@PAULWU:/c/users/paulwu/Desktop/ICT381/MyApp$ python`
Python 3.8.10 (default, Jun 22 2022, 20:18:18)`
 
[GCC 9.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from app import app
>>> from app import db
>>> with app.app_context():
...     db.create_all();
... 
>>> quit()
```

## Migrate`


- flask shell (then follow what MySql folder README file to create record)
- change the schema 
- flask db init
> - After this the migrations folder is created
- flask db migrate -m "my first migration"
- flask db upgrade

## OLD Reference

https://www.youtube.com/watch?v=gKsws78OfXE
