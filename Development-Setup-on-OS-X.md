Requirements:

* ruby 1.9.3
* postgres
* postgis

## Installing ruby

[RVM](http://rvm.io/) is recommended to get a specific ruby version.

Once it's set up you can install the required ruby version by running:

```sh
$ rvm install 1.9.3
```

Then rvm should automatically switch to 1.9.3 when you `cd` into the project directory.

## Installing postgres & postgis

The instructions on [this page](http://morphocode.com/how-to-install-postgis-on-mac-os-x/) seem to work well.

Once you have [homebrew](http://brew.sh/) installed you should be able to get running via the following steps.

First, install the packages

```
brew install postgres
brew install postgis
```

Next, set up postgres

```sh
# Initialize the database
# (you can also remove this dir first if you need to clear out an old db)
initdb /usr/local/var/postgres

# Start postgres on boot & start it now
ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist

# Check if it's running
export PGDATA='/usr/local/var/postgres'
pg_ctl status
```

Finally check postgis

```
createdb postgis_test
psql postgis_test
> CREATE EXTENSION postgis;
> SELECT PostGIS_Version();
> \q
```

And create a safecast user

```
createuser -s safecast
```

## Setting up ruby libs

Now cd into the project directory. This should switch you to ruby 1.9.3.

If you don't have bundler already installed, do so with:

```
gem install bundler
```

Then let bundler install the dependencies:

```
bundle install
```

## Setting up safecast databases

Now set up your local safecast databases:

```
rake db:create:all
rake db:schema:load
```

And now try running tests the tests

```
bundle exec rspec spec
```