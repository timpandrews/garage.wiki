1. SSH to production server (see massCode for details)
2. CD to project director: `/home/rocket/apps/garage`
3. Enable virtual env.  `$ source _env/bin/activate`
4. `$ git status`
5. Should be on the `origin/prod` Repo with a clean status, if not fix any issues
6. `$ git pull`
7. `$ pip install -r requirements.txt`
8. `$ python manage.py makemigrations`
9. `$ python manage.py migrate`
10. Execute restart script.  `$ restart`