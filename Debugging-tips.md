## Assuming patron status

To have your user assume a specific patron status, open a console in the desired environment. First, edit `ENV['ROOMS_DEFAULT_ADMINS']`, with yaml content, such that the yaml excludes the user you wish to edit. Then, set the user's `admin_roles_mask` to `nil` and edit the `patron_status` field to that of the desired patron. These values are set in `ENV['ROOMS_ROLES_AUTHORIZED']` yaml.

## Assets not loading

You may get the following error when compiling assets from Jenkins:

```
~$ RAILS_ENV=staging bundle exec rake assets:precompile
rake aborted!
NoMethodError: undefined method `digest_path' for nil:NilClass
```

Sometimes running the same command again will work (?!). 

Sometimes you will have to edit the environment file (i.e. staging.rb, production.rb, etc.) and set the digest to false:

```
# config/environments/staging.rb
config.assets.digest = false
```

Then you should be able to run the following and your application will appear without any assets:

```
RAILS_ENV=staging bundle exec rake assets:clobber
RAILS_ENV=staging bundle exec rake assets:precompile
touch tmp/restart.txt
```

Turn the digest back on and run the above one more time:

```
# config/environments/staging.rb
config.assets.digest = true
```

### I don't know why this works

This is just to keep this application plugging along with assets. I'm much more interested in moving this application into a containerized runtime so that assets are always compiled correctly and moreover I'd prefer decoupling the asset pipeline from rails and use webpack instead.



