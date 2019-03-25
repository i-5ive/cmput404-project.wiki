## Heroku (Backend)

1. Install the `heroku-cli`
2. Create a new heroku app (https://heroku.com)
3. Attach a postgress addon (with its url as `DATABASE_URL`)
3. Add the heroku remote to your clone of the repo
```bash
git remote add heroku URL_TO_HEROKU_GIT
```
4. Push to the heroku remote

## Frontend

### Local w/ remote backend
To use this method, you can just configure the frontend to use your heroku app url