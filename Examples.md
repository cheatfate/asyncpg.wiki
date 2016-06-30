Usage of PostgreSQL `COPY` statements.

``` nimrod
import asyncdispatch, asyncpg, strutils

var connStr = "host=localhost port=5432 dbname=travis_ci_test user=postgres"
var conn = waitFor connect(connStr)

waitFor makeCopyTo()
waitFor makeCopyFrom()
```
