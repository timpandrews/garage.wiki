# General Steps for Publishing To Production
1. Prepare main branch, merge all feature branches into main
1. Testing of main branch ????
1. Push main branch to prod branch
1. Pull prod branch onto production server

### On Production Server
**Git**    
`$ git checkout Prod`  
`$ git pull`  
 `$ git status`   

**Update Requirements**  
`$ pip install -r requirements.txt`

**DB Migrations**  
`$ python manage.py makemigrations`  
`$ python manage.py migrate`  

**Review .env & .env_template Files**  
`$ cd core`  
`$ sudo nano .env`  

