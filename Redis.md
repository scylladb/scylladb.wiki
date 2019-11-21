#### Redis Subcommands Support:

- Reference: https://redis.io/commands
- Scylla code: https://github.com/scylladb/scylla/tree/next/redis/commands

|subcommand | status| contributor |  todo |
|-----------|-------|-------------|-------|
| get       | done  |       |fix return value when key doesn't exist |
| ping      | done  |       |              |
| del     | done|       |support delete multiple keys once |
| select    | done|       |              |
| set    | done|       |              |
| echo      |not support|       |              |
| ttl    |not support|       |              |
| type    |not support|       |              |
| append  |not support|       |              |