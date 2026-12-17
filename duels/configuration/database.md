# `database.yml`

Location: `plugins/Duels/database.yml`

Read once at startup. A change needs a restart. Supported backends: `sqlite` (default, no setup), `mysql`, `mariadb`, `mongodb`.

```yaml
type: sqlite

mongodb:
  uri: "mongodb://localhost:27017"
  database: "duels"

mysql:
  host: "localhost"
  port: 3306
  database: "duels"
  username: "root"
  password: ""
  pool-size: 10

sqlite:
  file: "duels.db"
```
