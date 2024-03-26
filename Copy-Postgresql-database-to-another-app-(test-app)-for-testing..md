Add postgresql database to the target app.

Run:

```bash
heroku pg:copy -a source-app source-app::DATABASE_URL -a target-app target-app::HEROKU_POSTGRESQL_COLOR
```

Replace source-app, target-app and HEROKU_POSTGRESQL_COLOR accordingly.

Note, run this command to look up HEROKU_POSTGRESQL_COLOR.

```bash
heroku pg:info -a target-app
```

Then, run:

```bash
heroku pg:promote HEROKU_POSTGRESQL_COLOR -a target-app
```