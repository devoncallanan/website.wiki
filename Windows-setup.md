dependencies:

* node.js
* mysql

## Using MySQL
in git bash use `winpty mysql -u [user] -p`

Also the authentication protocol needs some modification
``` SQL
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password'
```

## git bash vs cmd
some interactive cli tools dont work well with git bash unless you use `winpty`. Or use the cmd