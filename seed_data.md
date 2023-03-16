1. `$ python manage.py dumpdata --natural-foreign --exclude=auth.permission --exclude=contenttypes --indent=4 > seed_data.json`
2. start psql: `$ sudo -u postgres psql`
3. `# \l` to list database
4. Stop server & close pgadmin so no one is using the db and it can be dropped
5. `# DROP DATABASE garage;`
6. Create empty db:  `# CREATE DATABASE garage;`
7. Grant user rights to db:  # GRANT ALL PRIVILEGES ON DATABASE garage TO rocket;
8. Exit psql: `# \q`
9. Comment out both @receiver functions in apps\garage\signals.py
10. `$ python manage.py migrate`
11. `$ python manage.py loaddata seed_data.json`
12. Remove comments from apps\garage\signals.py