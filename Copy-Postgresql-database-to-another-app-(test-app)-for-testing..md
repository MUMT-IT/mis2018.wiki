Add postgresql database to the target app.

Run:

```bash
heroku pg:copy -a source-app source-app::DATABASE_URL -a target-app target-app::HEROKU_POSTGRESQL_COLOR
```

Then, run:

```bash
heroku pg:promote HEROKU_POSTGRESQL_COLOR -a target-app
```