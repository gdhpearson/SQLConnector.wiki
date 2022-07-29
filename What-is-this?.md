This is a python script I'm working on that I'm hoping to release publicly once any kinds have been figured out.

In the meantime you are free to use it, and I appreciate any feedback.

# What is the purpose of this?

PyMysql is the standard library for writing MySQL queries from Python. However, I've always found the process for this really unfriendly for Python - essentially you end up writing full MySQL queries in a Python script.

This script builds upon the PyMysql library and creates a series of very intuitive features that allow writing to / reading / editing MySQL tables much easier.

It should be noted, this isn't designed for creating databases or tables. The idea is to make the regular usage cleaner and easier, rather than the initial setup or major operations.

# Guide to Use

## Initial setup

As the script builds on PyMysql you will need PyMysql installed before use.

`From sqlConnector import *`

This will import an object called SQLConnector into your python file.

To setup simple create a variable name of your choice and pass a dictionary with your MySQL login info (host, port, user, password, db).

```
loginInfo = {'host':'XXX',
              'port':'xxx',
              'user':'xxx',
              'password':'xxx',
              'db':'xxx'}

mysql = SQLConnector(loginInfo)
```

_Note: For security reasons you generally shouldn't be writing your login info directly into your Python file and you are probably better importing this from a separate file._

## Functions

### Test Connection

To test you've connected successfully you can use the testConnection function. This just returns the verion MySQL you are running, but only if the connection is successful.

```mysql.testConnection()
>>(('8.0.26',),)
```

### Connecting and Closing

You can explicitly connect and close to the database as needed, although as we'll see in a second, this isn't necessary.



