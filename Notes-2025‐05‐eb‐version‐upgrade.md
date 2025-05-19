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