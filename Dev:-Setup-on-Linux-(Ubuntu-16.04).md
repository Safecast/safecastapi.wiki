Requirements:

* Ruby 2.1.10
* PostgreSQL
* PostGIS

This setup has been tested on Ubuntu 16.04 and Elementary OS Loki (distros based on 16.04 and 16.10 should be ok)

## Installing Ruby

[RVM](http://rvm.io/) or [RBENV](https://github.com/rbenv/rbenv) is recommended to get a specific ruby version.

Once it's set up you can install the required ruby version by running:

RVM:
```sh
rvm install 2.1.10
```

RBENV:
```sh
rbenv install 2.1.10
```

Then rvm / rbenv should automatically switch to 2.1.10 when you `cd` into the project directory.


## Installing PostgreSQL & PostGIS

First, install the packages

### Postgresql

```sh
sudo apt-get install -y postgresql postgresql-contrib libpq-dev build-essential
echo `whoami` > /tmp/caller
sudo su - postgres
psql --command "CREATE ROLE `cat /tmp/caller` LOGIN createdb;"
exit
rm -f /tmp/caller
```

Check if it's running

```sh
service postgresql status
```

(it should be up and running. If not, you can start it with this command: `service postgresql start`)

### Postgis

```sh
sudo apt-get install postgis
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
(you might need to log with postgresql superuser to create this new "safecast" user. If so, run `sudo -u postgres -i`)

### Update Database Client Authentication (pg_hba.conf)

In the file : `/etc/postgresql/9.5/main/pg_hba.conf`
you need to add two lines, to allow the `safecast` user (created few lines above) to connect to the database without password (as there is no password written in the `database.yml` in the safecast rails project)

Your `pg_hba.conf` should look like this:
```
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 md5

```

You'll need to add the following lines:

Add this line:
```local   all             safecast                                trust```
below the line: `# "local" is for Unix domain socket connections only`

And add this line:
```host    all             safecast        127.0.0.1/32            trust```
below the line: `# IPv4 local connections:`

At the end, it should look like this:

```
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             safecast                                trust
local   all             all                                     peer
# IPv4 local connections:
host    all             safecast        127.0.0.1/32            trust
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 md5
```

Save and close the file.

## Setting up ruby libs

Now `cd` into the project directory. This should switch you to ruby 2.1.10. (you can check by running this command: `ruby -v`)

If you don't have bundler already installed, do so with:

```
gem install bundler
```

Then let bundler install the dependencies:

```
bundle install
```

## Setting up safecast databases

You might need to update the path to the postgis helper scripts in 'config/database.yml'
This occurs at multiple locations in the file: You need to change it for `development` and `test` config.
(Don't touch the production settings)

You need to change this line
```script_dir: /usr/local/share/postgis```

into this one:
```script_dir: /usr/share/postgresql/9.5/contrib/postgis-2.2/```

(be sure to adapt your postgresql version number and postgis version number - mine are 9.5 and 2.2)

You have to change this line for both the development and test config (line 19 and 48)

You can then run this command to avoid tracking the modificiation in the database.yml (and avoid pushing them in your next pull request - it would mess with other collaborators database settings).

```sh
git update-index --assume-unchanged config/database.yml

```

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
(never had this problem on my linux machine. but let's keep this part here, just in case)

If you get a warning similar to "Nokogiri was built against LibXML" when running rake tasks, you should be able to fix it by doing the following:

```
gem uninstall -a nokogiri
bundle config build.nokogiri --with-xml2-dir=/usr/local/opt/libxml2
bundle install
```

This will ensure that bundler builds nokogiri against the libxml provided by homebrew.
