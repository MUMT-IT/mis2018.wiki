# Backup data from pg container

Use pg_dump command with -a flag to backup data only.

```
docker exec -i mis2018_pg_1 pg_dump -U postgres -a -d mumtmis_dev > mumtmis_dev20190703.pgsql
```