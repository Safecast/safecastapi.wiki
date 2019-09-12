Requirements:

* Ruby
* PostgreSQL 9.x with PostGIS
* Elasticsearch 6.x

## Clone this repo

```sh
git clone git@github.com:Safecast/safecastapi.git
cd safecastapi
```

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

You'll want to add `psql` to your path. Add something like this to your shell:

```
export PATH="/Applications/Postgres.app/Contents/Versions/latest/bin:${PATH}"
```

### Using Docker

The `docker-compose.yml` file contains a `postgresql` container that can also be used for development.

Just run `docker-compose up postgresql`

### Testing

Create a safecast user

```
PGUSER=postgres createuser -s safecast
```

And check that the postgis extensions is available.

```
createdb postgis_test
psql postgis_test
> CREATE EXTENSION postgis;
> SELECT PostGIS_Version();
> \q
dropdb postgis_test
```

## Installing elasticsearch

You can install elasticsearch from [a variety of sources](https://www.elastic.co/downloads/elasticsearch), but using `docker-compose up elasticsearch` is recommended for this project.

## Setting up ruby libs

Now cd into the project directory. Rbenv should switch you to the ruby version defined in `.ruby-version`.

If you don't have bundler already installed, do so with:

```
gem install bundler --version $(tail -n1 Gemfile.lock)
```

Then let bundler install the dependencies:

```
bundle install
```

## Setting up safecast databases

Now set up your local safecast databases:

```
bundle exec rake db:create db:structure:load
bundle exec rake db:bootstrap
RAILS_ENV=test bundle exec rake db:structure:load
```

Note that we don't use `db:test:prepare` here but instead use create/load under both the development and test environment. This is due to our use of postgis and structure.sql (as opposed to schema.rb).

And now try running tests the tests

```
bundle exec rake
```

Then start the server

```
bundle exec rails server
```

As long as you ran the `db:boostrap` previously task you should be able to login at http://localhost:3000/en-US/users/sign_in using username `admin@safecast.org` and password `111111`.

## Troubleshooting

### Errors connecting to database

You may need to update your `config/database.yml` to point to the appropriate postgis script directory, host port, etc for your postgres installation. For example:

```
host: localhost
port: 5432
script_dir: '/Applications/Postgres.app/Contents/Versions/latest/share/postgresql/contrib/postgis-2.3/'
```

Please don't commit any the changes to this file.

### LibXML versions

If you get a warning similar to "Nokogiri was built against LibXML" when running rake tasks, you should be able to fix it by doing the following:

```
gem uninstall -a nokogiri
bundle config build.nokogiri --with-xml2-dir=/usr/local/opt/libxml2
bundle install
```

This will ensure that bundler builds nokogiri against the libxml provided by homebrew.
