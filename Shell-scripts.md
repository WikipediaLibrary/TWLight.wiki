# Shell scripts

A suite of shell scripts for performing various functions can be found in the /bin folder.

These scripts can be run with, for example `docker-compose exec twlight /app/bin/virtualenv_migrate.sh`.

## Migrating

The script `virtualenv_migrate.sh` will, for each TWLight app, run:

- `python manage.py createinitialrevisions`
- `python manage.py makemigrations`
- `python manage.py migrate`
- `python manage.py sync_translation_fields`

See the [official documentation](https://docs.djangoproject.com/en/1.11/topics/migrations/) for more on what each of these commands does.