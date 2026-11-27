## postgres command line 

access database
```
psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"
```

get roles 
```
\du
```

get databases
```
\l
```

connect to database
```
\c my_database
```

connection info 
```
\conninfo
```

get tables of databases
```
\dt *.*
```

get schemas of databases
```
\dt *.*
```

get views of databases
```
\dv
```

get index of databases
```
\di
```

get function of databases
```
\df
```

exit psql
```
\q
```