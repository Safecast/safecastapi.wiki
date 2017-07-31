Requirements:

* Ruby 2.1.10
* PostgreSQL
* PostGIS

## Installing Ruby

[RVM](http://rvm.io/) is recommended to get a specific ruby version.

Once it's set up you can install the required ruby version by running:

```sh
rvm install 2.1.10
```

Then rvm should automatically switch to 2.1.10 when you `cd` into the project directory.

**NOTE:** If this is the first time you're installing ruby and related gems, you may also need to run this to install the xcode command line tools. These will be used to compile some gems which include native extensions.

```
xcode-select --install
```

## Installing PostgreSQL & PostGIS

### Using Homebrew

The instructions on [this page](http://morphocode.com/how-to-install-postgis-on-mac-os-x/) seem to work well.

Once you have [homebrew](http://brew.sh/) installed you should be able to get running via the following steps.

First, install the packages

```
brew install postgres
brew install postgis
```

Next, set up postgres

```sh
# Start postgres on boot & start it now
# (homebrew output will include this line)
brew services start postgresql

# Check if it's running
PGDATA=/usr/local/var/postgres pg_ctl status
```

### Using MacPorts

If you want to use MacPorts, you should install postgis first, since it will automatically install the most recent supported version of postgres.

```
sudo port install postgis2
```

Note the version of postgres that was installed (9.3 as of when this was written), and install the server package:

```
sudo port install postgresql93-server
```

At the end of the install process, MacPorts tells you what you should do to initialize Postgres and make it run at bootup: refer to it as the authoritative version. The standard command is:

```
sudo port load postgresql93-server
```

You can then create the default database:
```
sudo mkdir -p /opt/local/var/db/postgresql93/defaultdb
sudo chown postgres:postgres /opt/local/var/db/postgresql93/defaultdb
sudo su postgres -c '/opt/local/lib/postgresql93/bin/initdb -D /opt/local/var/db/postgresql93/defaultdb'
```
Last, add '/opt/local/lib/postgresql93/bin' to your PATH (do yourself a favor and add it in your .bashrc).

```
PATH=/opt/local/lib/postgresql92/bin/:$PATH
```

You can now start the Postgres server (it will be done automatically at the next bootup)

```
cd /
sudo su postgres
/opt/local/lib/postgresql93/bin/pg_ctl -D /opt/local/var/db/postgresql93/defaultdb/ -l /opt/local/var/db/postgresql93/defaultdb/server.log start
exit
```

### Using Postgres.app

Download the [Postgres.app](https://postgresapp.com/) and move it to the Applications folder. The Postgres app comes preinstalled with PostGIS.

```
# Update the script_dir in the datbase.yml file for development. 
# Change it back to the previous setting before commiting code. 
script_dir: '/Applications/Postgres.app/Contents/Versions/latest/share/postgresql/contrib/postgis-2.3/'
```

### Testing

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

Now cd into the project directory. This should switch you to ruby 2.1.10.

If you don't have bundler already installed, do so with:

```
gem install bundler
```

Then let bundler install the dependencies:

```
bundle install
```

## Setting up safecast databases

Note: if you use Macports, you will have to update the path to the postgis helper scripts in 'config/database.yml' (this occurs at multiple locations in the file.

```
script_dir: /opt/local/share/postgresql93/contrib/postgis-2.1/
```

On Homebrew, you will be fine without changing anything.

Now set up your local safecast databases:

```
bundle exec rake db:create db:structure:load
bundle exec rake db:bootstrap
RAILS_ENV=test bundle exec rake db:structure:load
```

Note that we don't use `db:test:prepare` here but instead use create/load under both the development and test environment. This is due to our use of postgis and structure.sql (as opposed to schema.rb).

And now try running tests the tests

```
bundle exec rspec spec
```

Then start the server

```
bundle exec rails server
```

Once you run the `db:boostrap` task you should be able to login at http://localhost:3000/en-US/users/sign_in using username `admin@safecast.org` and password `111111`.

## LibXML versions

If you get a warning similar to "Nokogiri was built against LibXML" when running rake tasks, you should be able to fix it by doing the following:

```
gem uninstall -a nokogiri
bundle config build.nokogiri --with-xml2-dir=/usr/local/opt/libxml2
bundle install
```

This will ensure that bundler builds nokogiri against the libxml provided by homebrew.

## Setting up for running locally (OSX)
- edit (nano or other VIM editors) config/database.yml
- remove "#" from  host: localhost
- remove "#" from  port: 5432

