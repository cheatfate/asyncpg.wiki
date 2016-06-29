### Connection functions
proc connect*(connection: string): Future[apgConnection] =
proc reset*(conn: apgConnection): Future[void] =
proc close*(conn: apgConnection) =

### Pool functions
proc newPool*(size = 10): apgPool =
proc connect*(pool: apgPool, connection: string): Future[void] {.async.} =
proc close*(pool: apgPool) =

### Result functions
proc close*(apgres: apgResult) =
proc `[]`*(apgres: apgResult, index: int): PPGresult =
proc getValue*(pgres: PPGresult): string =
proc getRow*(pgres: PPGresult): Row =
proc getRows*(pgres: PPGresult, rows: int): seq[Row] =
template getAllRows*(pgres: PPGresult): seq[Row] =
iterator rows*(pgres: PPGresult): Row =
proc getAffectedRows*(pgres: PPGresult): int64 =

### Utility functions
proc setClientEncoding*(conn: apgConnection, encoding: string): Future[bool] {.async.} =
proc getClientEncoding*(conn: apgConnection): string =
proc getVersion*(): int =
proc getServerVersion*(conn: apgConnection): int =
proc getProtocolVersion*(conn: apgConnection): int =
