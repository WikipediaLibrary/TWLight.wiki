# Quick Installation for Developers

- Get [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/)
- Download the repository
- From the repository folder, run `docker-compose build && docker-compose up`
- Run migrations with `docker-compose exec twlight /app/bin/virtualenv_migrate.sh`
- Check the tool is running successfully at [localhost](http://localhost/)

See [[Shell scripts]] for guidance on running tests and other Django tools.

You can get an interactive shell with `docker-compose exec twlight bash`.

## Setting up editorconfig

This project uses [editorconfig](https://editorconfig.org/) to maintain consistent coding styles. Some IDEs and editors don't need to install a plugin for it to work, but others do. Please verify that you have the plugin installed if that is the case.
