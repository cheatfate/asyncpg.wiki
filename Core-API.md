1. Connection functions.
  * [connect()](#connect)
2. Pool functions.
7. Utility functions.
  * [unescapeBytea()](#unescapeBytea)

### Connection functions
[](#connect)``` nimrod
proc connect*(connection: string): Future[apgConnection] =
```
Makes a new connection to the database server.  
  
**Arguments**
* ``connection`` - string can contain one or more parameter settings separated by whitespace. You can find more information on format of this string in [PostgreSQL documentation](https://www.postgresql.org/docs/9.4/static/libpq-connect.html#LIBPQ-CONNSTRING).  
  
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
* `connection` - connection string, which will be used to connect pool's connections to PostgreSQL server. You can find more information on format of this string in [PostgreSQL documentation](https://www.postgresql.org/docs/9.4/static/libpq-connect.html#LIBPQ-CONNSTRING).  
  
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
``` nimrod
template withConnection*(pool: apgPool, conn, body: untyped) =
```
This template allow to use one connection from pool to perform multiple operations. Inside `withConnection` block, you can work with one particulare `apgConnection` object `conn`.
``` nimrod
withConnection(pool, conn) do:
  await setClientEncoding(conn, "WIN1252")
  var res = await exec("SELECT * FROM foo")
```  
  
**Arguments**  
* `pool` - pool object
* `conn` - name of variable, which receives connection from pool.  
  
  
---  
### Command execution functions
``` nimrod
macro exec*(conn: apgConnection|apgPool, statement: string, params: varargs[typed]): Future[apgResult] =
```  
Executes SQL statement on connection or pool. Many SQL statements supported.
  
**Arguments**  
* `conn` - can be `apgConnection` object or `apgPool` object.
* `statement` - string representing SQL statement to execute.
* `params` - variate number of parameters for SQL query. Supported types described on [Types conversion](https://github.com/cheatfate/asyncpg/wiki/Types-conversion) wiki page.  
  
**Return value**  
  
Function returns `Future[apgResult]` which will be available, when execution of SQL query will be completed.  
  
### Result functions
``` nimrod
proc close*(apgres: apgResult) =
```  
Closes result dataset. Also closes all results inside of `apgres` object in case of multiple SQL statements was executed.  
  
**Arguments**  
* `apgres` - result object.  
  
---  
``` nimrod
proc len*(apgres: apgResult): int =
```  
Returns number of SQL query's results stored inside `apgres` object.  

**Arguments**  
* `apgres` - result object.  
  
**Return value**  
  
Functions returns number of results stored inside `apgres object.  

---  
``` nimrod
proc `[]`*(apgres: apgResult, index: int): PPGresult =
```  
Returns result `PPGResult` by index `index` from `apgResult` object.  
  
**Arguments**  
* `apgres` - result object.
* `index` - index.  
  
**Return value**  
  
Returns `PPGResult` object.  

---

``` nimrod
proc getValue*(pgres: PPGresult): string =
```  
Get single result value as string.  
  
**Arguments**  
* `pgres` - result object.
  
**Return value**  
  
Functions returns result value as string.  
  
---
``` nimrod
proc getRow*(pgres: PPGresult): Row =
```  
Get one row from result.  
  
**Arguments**  
* `pgres` - result object.
  
**Return value**  
  
Function returns _Row_ object, which encapsulates result's row.  
  
---
``` nimrod
proc getRows*(pgres: PPGresult, rows: int): seq[Row] =
```  
Get number of rows from result.  
  
**Arguments**  
* `pgres` - result object.
* `rows` - number of rows to return. If `rows == -1` all rows from result's dataset will be returned.
  
**Return value**
  
Function returns sequence of `rows` count rows from result dataset as `seq[Row]`.  
  
---
``` nimrod
template getAllRows*(pgres: PPGresult): seq[Row] =
```  
Get all rows from result dataset. This template is alias for `getRows(pgres, -1)`.  
  
**Arguments**  
* `pgres` - result object.  
  
**Return value**  
  
Function returns all rows from result dataset as `seq[Row]`.  
  
---
``` nimrod
iterator rows*(pgres: PPGresult): Row =
```  
Iterates over result dataset rows.  
  
**Arguments**  
* `pgres` - result object.  
  
**Return value**  
  
Iterator returns `Row` object for all rows in result dataset.  
  
---
``` nimrod
proc getAffectedRows*(pgres: PPGresult): int64 =
```
Get number of rows affected by SQL query.  
  
**Arguments**  
* `pgres` - result object  
  
**Result value**  
  
Function returns number of rows affected by SQL query.  
  
---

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
  
---
``` nimrod
proc escapeString*(conn: apgConnection, str: string): string =
```
Escapes a string for use within an SQL command according to rules of connection. Do not use escaping if you are using parameters `params` in `exec` macro.

``` nimrod
var name = "'; SELECT 1;"
# Escaping is not needed
await exec(conn, "SELECT * FROM people WHERE name=$1", name)
# Escaping needed
await exec(conn, "SELECT * FROM people WHERE name='" & escapeString(conn, name) & "';")
```
  
**Arguments**
* `conn` - established connection to PostgreSQL server.  
  
**Return value**  
  
Function returns escaped string which can be used in SQL command.  
  
---  
``` nimrod
proc escapeBytea*(conn: apgConnection, buf: pointer, size: int): string =
```  
Converts binary data to PostgreSQL's BYTEA string representation. You don't need to convert binary data to string, if you are using `params` in `exec` macro.

``` nimrod
var bindata = array['\x00', '\x01', '\x02']

# Conversion not needed.
var query = "INSERT INTO binData VALUES ($1)"
var res = await exec(conn, query, bindata)

# Conversion needed.
var query = "INSERT INTO binData VALUES (" & escapeBytea(conn, addr(bindata[0]), len(bindata) & ");"
var res = await exec(conn, query)
```
  
**Arguments**  
* `conn` - established connection to PostgreSQL server.  
* `buf` - pointer to binary data buffer.
* `size` - length of binary data buffer in bytes.
  
**Return value**  
  
Function returns string representation of PostgreSQL's BYTEA type.  
  
---  
[](#unescapeBytea)``` nimrod
proc unescapeBytea*(str: string): seq[char] =
```  
Converts PostgreSQL's BYTEA string representation back to `seq[char]`.  
  
**Arguments**  
* `str` - BYTEA string representation.  
  
**Return value**  
  
Function returns `seq[char]` representation of PostgreSQL's BYTEA string.  
  

