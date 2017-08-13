### First Time Deploy

1. Run `heroku create`, **make sure you only run this once**
2. Run `heroku addons:create heroku-postgresql:hobby-dev` to add Postgres to our Heroku app
3. Add your environment variables by running `heroku config:set [CONFIG_VAR_KEY]=[config var value]` for each config variable _except the `DB_*` ones_. <br/> **Do not run this command literally, you need to fill in the values**
4. Run `git push heroku master` to deploy your application
5. Follow its progress after that finishes with `heroku logs --tail` to make sure it completes

### Subsequent Deploys

1. Run `git push heroku master` to deploy your application
2. Follow its progress after that finishes with `heroku logs --tail` to make sure it completes

### Restart Server

If you need to restart your server, but don't have new code to deploy (For instance, you want to see error messages again from a failed build) run `heroku restart`