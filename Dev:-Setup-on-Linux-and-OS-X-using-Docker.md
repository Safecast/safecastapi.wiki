This setup has been tested on Fedora 30.

In order to make it easier to get started and to troubleshoot environment issues, we provide a Dockerized development environment. This is the only supported development configuration; however, people who want to run the application locally can examine the `Dockerfile`s to determine what dependencies they need to install. It is also possible to use Docker for Postgres and Elasticsearch, but not for application development; this is, again, not documented below.

## Installing dependencies

### Docker

Follow the [Docker Engine community edition instructions for your operating system](https://docs.docker.com/install/).

On Linux, in order to interact with Docker without using `sudo`, you will need to add yourself to the `docker` group, then log out and log back in: `sudo usermod --append --groups docker <your user name>`

### docker-compose

Follow the [docker-compose installation instructions](https://docs.docker.com/compose/).

## Initialization

The development and test databases need to be initialized. The development database will be pre-configured with an `admin` user (see below, in "Development," for the default password).

Run `bin/initialize_databases.bash` once to take care of this step.

## Development

Some shortcut scripts have been written to ease development.

* To run the development server: `bin/run_dev_server.bash`
* To run the full test suite: `bin/run_tests.bash`
* To rebuild dependencies: `docker-compose build app`. Using `bundler install` directly inside a container instance will not create persistent changes.
* To connect to the running Postgres instance, either:
  * `docker-compose exec postgresql psql` to directly run the `psql` command inside the postgresql container
  * Run `psql` or your client of choice as you would normally, on your host machine: `psql -h localhost -U safecast safecast_development`
* To start the development container and open a shell inside it, so that you can run any command: `bin/run_shell.bash`
  * To run the development server inside the shell, run `docker_bin/run_dev_server.bash`
  * To run a single test inside the shell, run `docker_bin/run_test.bash <test identifier>`
  * To run all tests inside the shell, run `docker_bin/run_test.bash spec`
  * To run rubocop: `bundle exec rubocop`
* You can also use `docker exec` to run additional commands in another shell session.
  * `docker exec -i <Container ID> bundle exec rails server -b 0.0.0.0`
  * `docker exec -i <Container ID> bundle exec rspec spec/models/user_spec.rb`

When the development server is running, you can connect to [http://localhost:3000](http://localhost:3000) and log in with username `admin@safecast.org` and password `111111`.

To log in as a non-moderator, log in with username `user1@safecast.org` or `user2@safecast.org` and password `111111`

There appears to be an [issue with Docker and terminal history behavior](https://github.com/moby/moby/issues/33794) that comes up from time to time; a quick fix is to resize the terminal window, or to follow one of the suggestions in that issue's thread.

## Ports

The docker-compose file exposes well-known ports on your host to make access easier:

* `3000` for the Web server
* `9200` for the Elasticsearch server
* `5432` for the Postgres server

In some cases, these may conflict with servers already running on your host. You can override the ports by exporting the following environment variables:

* `SC_API_WEB_PORT`
* `SC_API_ELASTIC_PORT`
* `SC_API_POSTGRES_PORT`
