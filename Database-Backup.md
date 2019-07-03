# Backup data from pg container

Use **pg_dump** command to backup data and schema (backup data only fails to restore due to circular references). Flag --exclude-data-table to exclude **alembic_version** table.

```
docker exec -i mis2018_pg_1 pg_dump -U postgres --exclude-data-table=alembic-version -d mumtmis_dev > mumtmis_dev20190703.pgsql
```