
## 0. Start a local instance

```
./up.sh
```

## 1. Download recent production backup

Connect to AWS dashboard, and navigate to the S3 service, then to a bucket named `gigadb-database-backups`. It should be accessible in the URL [https://ap-east-1.console.aws.amazon.com/s3/buckets/gigadb-database-backups?region=ap-east-1](https://ap-east-1.console.aws.amazon.com/s3/buckets/gigadb-database-backups?region=ap-east-1)

After changing the sorting order to last-modified descending order, you will find
a file named like`gigadb_gigascience-upstream-gigadb-website_live_YYYYMMDD.backup` near the top.

where `YYYYMMDD` is a very recent date.

## 2. Terminate existing connections

```
docker-compose run --rm test psql -h database -p 5432 -U gigadb -d postgres -c "SELECT pg_terminate_backend(pg_stat_activity.pid) FROM pg_stat_activity WHERE pg_stat_activity.datname = 'gigadb';"
```
>Note: You will be asked for a password. You will find it in the `.secrets` file as the value of the `GIGADB_PASSWORD` variable.

## 3. Drop and recreate the database

Run the following two commands one after the other:

```
docker-compose run --rm test psql -h database -p 5432 -U gigadb postgres -c 'drop database gigadb;'
```

```
docker-compose run --rm test psql -h database -p 5432 -U gigadb postgres -c 'create database gigadb owner gigadb;'
```

## 4. Copy the downloaded production backup file in your gigadb checkout

In your GigaDB git checkout, there is a `sql` directory, that's where the file can be copied to:

```
cp ~/Downloads/gigadb_gigascience-upstream-gigadb-website_live_20250330.backup sql/
```

## 5. Load the production into your local  database

```
docker-compose run --rm test psql -h database -U gigadb -d gigadb -f '/var/www/sql/gigadb_gigascience-upstream-gigadb-website_live_20250330.backup'
```

Then hard-refresh a couple of time (there maybe a database error message the first time, ignore it) your local instance in your web browser