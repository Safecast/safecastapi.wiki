This setup has been tested on Fedora 30.

## Installing dependencies

### Ruby build dependencies

The approach varies by distribution.

* On Fedora: `sudo dnf install @development-tools libffi-devel ncurses-devel openssl-devel postgis postgresql postgresql-contrib postgresql-devel readline-devel.x86_64 sqlite-devel.x86_64 zlib-devel`
* On Debian and Ubuntu: `sudo apt-get install build-essential libffi-dev libncurses-dev libsqlite3-dev libssl-dev libreadline-dev libpq-dev postgis postgresql postgresql-contrib zlib1g-dev`

### Ruby

As with most Ruby projects, developers should use a version manager tool like [`rvm`](http://rvm.io/) or [`rbenv`](https://github.com/rbenv/rbenv) to manage their project's dependencies. Layering a tool like `direnv` on top of `rbenv` is also a good idea.

### Docker

Follow the [Docker Engine community edition instructions for your distribution](https://docs.docker.com/install/).

### docker-compose

Follow the [docker-compose installation instructions](https://docs.docker.com/compose/).

### Project dependencies

`cd` into the project directory.

First, install Bundler: `gem install bundler`

Then, let Bundler install the rest of the dependencies: `bundle install`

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
