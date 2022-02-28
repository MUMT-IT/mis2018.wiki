### How to deploy command.

Make sure the database is backup. 

How to backup database
```
$ heroku pg:backups:capture -a mumtmis;
```
How to download database
```
$ heroku pg:backups:download -a mumtmis;
```
Create and Drop Database
```
$ psql -U postgres;
```
```
$ \l;
```
```
$ \q;
```
```
$ dropdb -U postgres mumtmis;
```
```
$ createdb -U postgres mumtmis;
```
```
$ pg_restore -U postgres --no-acl --no-owner -d mumtmis latest.dump;
```
```
$ git push heroku master;
```
If not add
```
$ git remote add heroku https://git.heroku.com/mumtmis.git;
```
```
$ git remote -v;
```
```
$ git push heroku master;
```
Update on cloud
```
$ heroku run flask db upgrade;
```
Go to website
```
$ git add;
```
```
$ git commit;
```
```
$ git push;
```
Check master and origin to match
```
$ git log;
```
Pull request to GitHub

Merge pull request

Fetch upstream 
```
$ git fetch upstream master;
```
Check the differences
```
$ git diff upstream/master;
```
If edit model database

Do backup database

Push origin
```
$ git push;
```
```
$ git push heroku master;
```