Requirements:

* Ruby
* PostgreSQL 9.x with PostGIS

## Installing Ruby

[rbenv](https://github.com/rbenv/rbenv) is recommended to get a specific ruby version.

Once it's set up you can install the required ruby version by running:

```sh
rbenv install $(cat .ruby-version)
```

Then rbenv should automatically switch to the proper version when you `cd` into the project directory.

**NOTE:** If this is the first time you're installing ruby and related gems, you may also need to run this to install the xcode command line tools. These will be used to compile some gems which include native extensions.

```
xcode-select --install
```

## Installing PostgreSQL & PostGIS

### Using Postgres.app

Download the [Postgres.app](https://postgresapp.com/) and move it to the Applications folder. The Postgres app comes preinstalled with PostGIS.

```
# Update the script_dir in the datbase.yml file for development. 
# But don't commit the changes back to the git repo
script_dir: '/Applications/Postgres.app/Contents/Versions/latest/share/postgresql/contrib/postgis-2.3/'
```

### Using Docker

See [PostgreSQL on Docker](../PostgreSQL-on-Docker) for details on using docker to run the required PostgreSQL + Postgis installation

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
gem install bundler --version $(tail -n1 Gemfile.lock)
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

