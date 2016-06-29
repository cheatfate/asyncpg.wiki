### Connection functions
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
* `conn` - connection, which must be reset.

**Return value**  
  
Returns `Future[void]` which becomes completed, when _reset_ operation completes.
  
---  

``` nimrod
proc close*(conn: apgConnection) =
```
Closes the connection to the server.  
  
**Arguments**  
  
* `conn` - connection to be closed.  

---  
### Pool functions  
---  
``` nimrod
proc newPool*(size = 10): apgPool =
```  
Creates new pool of connections to PostgreSQL server.  
  
**Arguments**  
  
* `size` - number of connections in pool, _default value_ is 10 connections.  
  
**Return value**  
  
Returns `apgPool` object.  
  
---  
``` nimrod
proc connect*(pool: apgPool, connection: string): Future[void] {.async.} =
```
Makes a new connection for whole pool to the database server.  
  
**Arguments**  
  
* `pool` - pool object.
* `connection` - connection string, which will be used to connect pool's connections to PostgreSQL server. You can find more information on format of this string in [PostgreSQL documentation](https://www.postgresql.org/docs/9.1/static/libpq-connect.html).  
  
**Return value**  
  
Function returns future `Future[void]`, which completes, when all pool connections will connected to PostgreSQL server.  
  
---  
``` nimrod
proc close*(pool: apgPool) =
```
Closes all pool connections  
  
**Arguments**  
  
* `pool` - pool object.  
  
---  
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

### Asynchronous notify functions
``` nimrod
proc listenNotify*(conn: apgConnection|apgPool, channel: string): Future[void] =
```
Start listening for a notification on channel `channel`. This function executes `LISTEN "channel"` SQL query on connection or pool. You can get more information about in [PostgreSQL documentation](https://www.postgresql.org/docs/9.4/static/sql-listen.html).  
  
**Arguments**  
* `conn` - established connection `apgConnection` or pool object `apgPool`.
* `channel` - name of channel (any identifier).  
  
**Return value**  
  
Functions returns `Future[void]` which completes, when operation will be completed.  
  
---  

``` nimrod
proc unlistenNotify*(conn: apgConnection|apgPool, channel: string): Future[void] =
```   
Stop listening for a notification on channel `channel`. This function executes `UNLISTEN "channel"` SQL query on connection or pool. You can get more information about in [PostgreSQL documentation](https://www.postgresql.org/docs/9.4/static/sql-unlisten.html).  
  
**Arguments**  
* `conn` - established connection `apgConnection` or pool object `apgPool`.
* `channel` - name of channel (any identifier).  
  
**Return value**  
  
Functions returns `Future[void]` which completes, when operation will be completed.  
  
---  

``` nimrod
proc sendNotify*(conn: apgConnection|apgPool, channel: string, payload: string): Future[void] =
```  
Function generates notification on channel `channel` with payload `payload`. Size of payload is limited to 8000 bytes because of PostgreSQL limitation. More information you can find in [PostgreSQL documentation](https://www.postgresql.org/docs/9.0/static/sql-notify.html).  
  
**Arguments**  
* `conn` - established connection `apgConnection` or pool object `apgPool`.
* `channel` - name of channel (any identifier).  
* `payload` - string can be sent along with the notification. Size of string is limited to 8000 bytes.  
  
**Return value**  
  
Functions returns `Future[void]` which completes, when operation will be completed.  
  
---
``` nimrod
proc notify*(conn: apgConnection|apgPool, channel: string): Future[apgNotify] =
```
Make future for PostgreSQL asynchronous notify mechanism. Future will be completed immediately when notify on channel `channel` will be received. Be sure to start listening for notifies on channel `channel` via call to `listenNotify()`.
  
**Arguments**  
* `conn` - established connection `apgConnection` or pool object `apgPool`.
* `channel` - name of channel (any identifier).  
  
**Return value**
  
Functions returns `Future[apgNotify]` which will be completed when asynchronous notify arrives. You can setup your own `complete` callback on this future.  


### Utility functions
``` nimrod
proc setClientEncoding*(conn: apgConnection, encoding: string): Future[void] {.async.} =
```  
Functions sets default character set encoding on connnection `conn` using `encoding`. You can see available character sets in [PostgreSQL documentation](https://www.postgresql.org/docs/9.4/static/multibyte.html).  
  
**Arguments**  
* `conn` - established connection `apgConnection`.
* `encoding` name of character set encoding.  
  
**Return value**  
Functions returns `Future[void`, which completes when operation will be completed.

---  
``` nimrod
proc getClientEncoding*(conn: apgConnection): string =
```  
Get current character set encoding for connection.  
  
**Arguments**  
* `conn` - established connection `apgConnection`.  
  
**Return value**  
  
Function returns current character set encoding.  
  
---  
``` nimrod
proc getVersion*(): int =
```
Get version of LibPQ library.  
  
**Return value**  
  
Function returns LibPQ library version as integer.  

---  
``` nimrod
proc getServerVersion*(conn: apgConnection): int =
```
Get PosgreSQL server version.  
  
**Arguments**  
* `conn` - established connection to PostgreSQL server.  
  
**Return value**  
  
Function returns PostgreSQL server version as integer.  
  
---
``` nimrod
proc getProtocolVersion*(conn: apgConnection): int =
```
Get PostgreSQL protocol version.  
  
**Arguments**
* `conn` - established connection to PostgreSQL server.
  
**Return value**  
  
Function returns PostgreSQL protocol version as integer.