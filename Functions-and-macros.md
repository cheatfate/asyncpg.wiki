### Connection functions
---  
``` nimrod
proc connect*(connection: string): Future[apgConnection] =
```
Makes a new connection to the database server.  
  
**Arguments**
* ``connection`` - string can contain one or more parameter settings separated by whitespace. You can find more information on format of this string in [PostgreSQL documentation](https://www.postgresql.org/docs/9.1/static/libpq-connect.html).  
  
**Return value**  
  
Returns `Future[apgConnection]` which completes, when connection will be established. Future holds value of `apgConnection`, which can be used to execute SQL queries.  
  
----  


``` nimrod
proc reset*(conn: apgConnection): Future[void] =
```
Resets the communication channel to the server.  
  
This function will close the connection to the server and attempt to reestablish a new connection to the same server, using all the same parameters previously used. This may be useful for error recovery if a working connection is lost.  

**Arguments**
* conn - connection, which will be resetted.

**Return value**  
  
Returns `Future[void]` which becomes completed, when _reset_ operation completes.
  
``` nimrod
proc close*(conn: apgConnection) =
```
Closes the connection to the server.

### Pool functions
``` nimrod
proc newPool*(size = 10): apgPool =
```
``` nimrod
proc connect*(pool: apgPool, connection: string): Future[void] {.async.} =
```
``` nimrod
proc close*(pool: apgPool) =
```

### Command execution functions
``` nimrod
macro exec*(conn: apgConnection|apgPool, statement: string, params: varargs[typed]): Future[apgResult] =
```

### Result functions
``` nimrod
proc close*(apgres: apgResult) =
```
``` nimrod
proc `[]`*(apgres: apgResult, index: int): PPGresult =
```
``` nimrod
proc getValue*(pgres: PPGresult): string =
```
``` nimrod
proc getRow*(pgres: PPGresult): Row =
```
``` nimrod
proc getRows*(pgres: PPGresult, rows: int): seq[Row] =
```
``` nimrod
template getAllRows*(pgres: PPGresult): seq[Row] =
```
``` nimrod
iterator rows*(pgres: PPGresult): Row =
```
``` nimrod
proc getAffectedRows*(pgres: PPGresult): int64 =
```

### Utility functions
``` nimrod
proc setClientEncoding*(conn: apgConnection, encoding: string): Future[bool] {.async.} =
```
``` nimrod
proc getClientEncoding*(conn: apgConnection): string =
```
``` nimrod
proc getVersion*(): int =
```
``` nimrod
proc getServerVersion*(conn: apgConnection): int =
```
``` nimrod
proc getProtocolVersion*(conn: apgConnection): int =
```
