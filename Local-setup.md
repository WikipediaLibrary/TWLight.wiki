# Quick Installation for Developers

- Get [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/)
- Download the repository
- From the repository folder, run `docker-compose build && docker-compose up`
- Run migrations with `docker-compose exec twlight /app/bin/virtualenv_migrate.sh`
- Check the tool is running successfully at [localhost](http://localhost/)

See [[Shell scripts]] for guidance on running tests and other Django tools.

You can get an interactive shell with `docker-compose exec twlight bash`.
