Download updates from upstream.

```
$ git fetch upstream master
```
Check the differences.

```
$ git diff upstream/master
```


Merge to the master branch.

```
$ git merge upstream/master
```

```
$ git commit -m 'merged from upstream'
```

### Do not forget to upgrade the database.

```
$ flask db upgrade
```