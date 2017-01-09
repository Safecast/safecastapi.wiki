# Preparation

* Install Docker. See https://docs.docker.com/engine/getstarted/step_one/
* Install PostgreSQL with PostGIS extension.
  * Change setting to accept TCP connection from outside.
   * Change to `listen_addresses = '*'` in `postgresql.conf`
   * Allow non-local connections from user "safecast"
     * For example, `host all safecast 10.0.0.0/8 trust`
* Create `.ruby-version` and `.ruby-gemset` with `2.1.10` and `safecastapi`
  * TODO: add these files to repository

# Creating container image

* Save following content as `Dockerfile` in "safecastapi" directory and run `docker build -t safecastapi/app .`

```
FROM ubuntu:16.04

MAINTAINER Eito Katagiri <eitoball@gmail.com>

ENV DEBIAN_FRONTEND noninteractive

RUN apt-get update
RUN apt-get install -y build-essential curl git libreadline-dev libpq-dev libssl-dev libxml2-dev libxslt-dev postgresql-client npm
RUN npm install -g n && n stable
RUN git clone https://github.com/sstephenson/rbenv.git ~/.rbenv && git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build && git clone https://github.com/jf/rbenv-gemset.git ~/.rbenv/plugins/rbenv-gemset

RUN echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc && echo 'eval "$(rbenv init -)"' >> ~/.bashrc

RUN mkdir /src
WORKDIR /src

COPY .ruby-gemset .ruby-version Gemfile Gemfile.lock /src/
RUN bash -i -c 'rbenv install '`cat .ruby-version`
RUN bash -i -c 'gem i bundler' && bash -i -c 'bundle install'

EXPOSE 3000
VOLUME /src

CMD /bin/bash
```

* You should get output like following in the end when image is created.

```
Step 16 : CMD /bin/bash
 ---> Running in abcd1234efgh
 ---> 1234abcd5678
Removing intermediate container abcd1234efgh
Successfully built 1234abcd5678
```

# Executing container

* Execute container by run `docker run -it -p 3000:3000 -v $(pwd):/src --net=host safecastapi/app /bin/bash`.
* Leave shell session that running container while you are working.
  * You can run usual commands like `bundle exec rails server -b 0.0.0.0` and `bundle exec rake spec`.
* When you want to run "rails server", you need to use `-b' option to accept non-local connection, e.g. `bundle exec rails server -b 0.0.0.0`
* You could use `docker exec` to run commands in another shell session.
  * `docker exec -i <Container ID> bundle exec rails server -b 0.0.0.0`
  * `docker exec -i <Container ID> bundle exec rspec spec/models/user_sper.rb`