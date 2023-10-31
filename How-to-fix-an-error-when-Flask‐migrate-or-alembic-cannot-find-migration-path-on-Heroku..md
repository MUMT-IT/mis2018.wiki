Code deploy to Heroku is located under /app folder. So, if the migrations folder is in app/migrations on your local machine. You might need to run flask db script like this:

```Bash
heroku run flask db upgrade -d /app/app/migrations
```