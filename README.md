setup a database postgres server

```bash
# ./init-env.sh
docker run --pull always --name db -d --rm -p 5432:5432 -e POSTGRES_DB=water -e POSTGRES_USER=water -e POSTGRES_PASSWORD=water postgres:latest
```

run the server

```bash
flask --app app run
```

init some data

```bash
flask --app app sample-data
```
