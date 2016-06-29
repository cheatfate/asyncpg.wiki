# Types

``` nimrod
apgConnection* = ref object of RootRef
```
_apgConnection_ object represents connection to PostgreSQL server.        

``` nimrod
PPGResult* = ref object of RootRef
```
_PPGResult_ object represents **single** result dataset of executed SQL query.  

``` nimrod
apgResult* = ref object of RootRef
```
_apgResult_ object represents result's dataset of executed SQL query or queries. _apgResult_ can hold results of multiple SQL queries, so it have an array of _PPGResult_ objects, which can be accessed via `[]` procedure.

``` nimrod
apgPool* = ref object of RootRef
```
_apgPool_ object represents pool of connections to PostgreSQL server

``` nimrod
apgNotify* = object
  channel*: string # channel name
  payload*: string # payload data
  bepid*: int      # PID of PostgreSQL's worker process
```
_apgNotify_ object represents PostgreSQL's asynchronous notify ([Asynchronous notification](https://www.postgresql.org/docs/9.4/static/libpq-notify.html)).

``` nimrod
Row* = seq[string]
```  
_Row_ object represents row of a dataset.

``` nimrod
JsonB* = distinct JsonNode
```
_JsonB_ object represents PostgreSQL's **jsonb** type. This type can be used to represent Nim's [JsonNode](http://nim-lang.org/docs/json.html) object as PostgreSQL's **jsonb** type in SQL query.

``` nimrod
Json* = distinct JsonNode
```
_Json_ object represents PostgreSQL's **json** type. This type can be used to represent Nim's [JsonNode](http://nim-lang.org/docs/json.html) object as PostgreSQL's **json** type in SQL query.
