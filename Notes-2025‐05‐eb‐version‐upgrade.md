## 2025-05-19

Beanstalk env safecastingest-prd-wrk-004 got unintentionally upgraded to ruby 3.4.2 so will attempt updating the app to match.

First I'm trying to leave most of the gems in place but update the ruby.

### pq

pq dependency resolved with

```
brew install postgresql@17
bundle config build.pg --with-pg-config=/opt/homebrew/bin/pg_config-17
```

to use this db I did

```
brew services start postgresql@17
```

and added this to envrc

```
export PATH="/opt/homebrew/opt/postgresql@17/bin:$PATH"
```

### gems for stdlib removal

Then had to add a bunch of gems for stuff removed from ruby stdlib in 3.4. See additions to gemfile

### Rubocop

next RuboCop

```
Error: RuboCop found unknown Ruby version 3.4 in `.ruby-version`.
Supported versions: 2.0, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 3.0, 3.1, 3.2, 3.3
```

rubycop was mostly fixed with `rubocop -A` on new version. Changes look safe enough.

### Psych

```
Psych::AliasesNotEnabled:
  Cannot load database configuration:
  Alias parsing was not enabled. To enable it, pass `aliases: true` to `Psych::load` or `Psych::safe_load`.
```

Looks like starting with v4, psych doesn't allow aliases which the DB config uses. Pinned back to `~>3.3`.

### db setup

`rake db:create` doesn't seem to be working. Trying postgres built in commands to create a safecast superuser.

```
createuser -s safecast
```

did the trick to get the db created. No postgis though so will need to work how how to install that.

```
brew install postgis
```

installed a _lot_ of stuff, but seemed to do the trick. Was able to create & load after that:

```
bundle exec rake db:create
bundle exec rake db:structure:load
```

### ES

also needed to have ES running for the tests

```
docker compose up -d elasticsearch
```

### rspec mock

Ran into https://github.com/rspec/rspec-mocks/issues/1446 so locked rspec-mock. Repo is deprecated. Looks like it's a monorepo now https://github.com/rspec/rspec/tree/main/rspec-mocks

### rspec integrations

seeing a lot of this

```
wrong number of arguments (given 2, expected 1)
```

attempting to call `post(*)` or get. Looks like the rspec integration tests now expect slightly different args. I tried claude, but that just landed me in getting all HTML responses.

Work so far is on https://github.com/Safecast/safecastapi/pull/1035

## 2025-05-22

Got tests working with a little bit of parameter handling. Also pushed updates to fix warnings.

Next need to get CI working.

Working on `.circleci/Dockerfile` using `export DOCKER_DEFAULT_PLATFORM=linux/amd64` to force amd64 on docker build.

Ended up updating to docker buildx, got things basically passing. Next is sorting out eb packaging

Got things working after applying the iam updates that I figured out for ingest: https://github.com/Safecast/infrastructure/pull/46

Now working on eb script updates. These should be mostly copyable from https://github.com/Safecast/ingest/pull/120

## 2025-05-24

All of the critical ebextenions seems to have worked. I commented out a few that didn't, most notably log file collection. Will have to sort that out later.

I also removed yarn, but it's unclear if the app still requires that. It might for web serving.

