
***
##  Can watch the following YouTube Video, but it has assumed a database and the original table system has been created

[This Video](https://www.youtube.com/watch?v=ca-Vj6kwK7M)

## Namely, the following has been done: create the Database and original tables

- Ensure SQL Server is started: sudo service mysql start
- Use the MySQL GUI (e.g., Table Plus) to create the database, as specified in the config statement, such as the "pythonflask" in the following

> ```
> mysql://root:password@localhost/pythonflask
> ```

- Then use the following python statements to create the tables

> ```
> (venv) paulhjwu@PAULWU:/c/users/paulwu/Desktop/ICT381/MyApp$ python`
> Python 3.8.10 (default, Jun 22 2022, 20:18:18)`
>  
> [GCC 9.4.0] on linux
> Type "help", "copyright", "credits" or "license" for more information.
> >>> from app import app
> >>> from app import db
> >>> with app.app_context():
> ...     db.create_all();
> ... 
> >>> quit()
> ```

## Or alternatively, you can use flask shell to accomplish the same thing, creating of tables, and even insert some records:

> $ flask shell 
>  
> \>>> db.create_all() 
> 
> \>>> u = Employee("Paul Wu", "paulwu@abc.com")
> 
> \>>> db.session.add(u)
> 
> \>>> db.commit()
> 
> \>>> employee = Employee.query.all()
> 
> \>>> employee
> 
> \>>> k = employee[0]
> 
> \>>> print(k)
> 
> \>>> k.name = "John Woo"
> 
> \>>> db.session.commit(k)
> 
> \>>> db.session.delete(k)
> 
> \>>> db.commit()
> 

## Use Flask Migrate to record the migration, intall Flask-Migrate, and add the following statemes

> ```
> from flask_migrate import Migrate
> migrate = Migrate(app, db)
> ```

- flask db init
> - After this the migrations folder is created,
> - if the following does not work directly, needs to export FLASK_APP='TheFileThatRunsTheApp.py'
- flask db migrate -m "my first migration"
- flask db upgrade

## OLD Reference

https://www.youtube.com/watch?v=gKsws78OfXE
