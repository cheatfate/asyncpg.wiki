### Connection functions
``` nimrod
proc connect*(connection: string): Future[apgConnection] =
```
``` nimrod
proc reset*(conn: apgConnection): Future[void] =
```
``` nimrod
proc close*(conn: apgConnection) =
```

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
