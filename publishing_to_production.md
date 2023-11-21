# General Steps for Publishing To Production
1. Prepare main branch, merge all feature branches into main.  Do any cleanup or testing you need before merging main into prod
1. Testing of main branch ????
1. Create New Branch called prod.  Check to make sure there are no existing branches named prod.  If so rename.  See Step 5
1. Pull prod branch onto production server

   _from production server command line_

   `$ cd ~/apps/garage`  
   `$ git status`

   _Git_    
   `$ git checkout Prod`  
   `$ git pull`  
        * if you get errors, you should _**probably**_ use the rebase option (`$ git config pull.rebase true` and 
        then run `$ git pull` again)  
   `$ git status`   

   _Update Requirements_  
   ?? virtual env on production server??  
   `$ pip install -r requirements.txt`

   _DB Migrations_  
   `$ python manage.py makemigrations`  
   `$ python manage.py migrate`  

   _Review .env & .env_template Files_  
   `$ cd core`  
   `$ sudo micro.env`  

   _Restart Server_  
   `$ sudo systemctl restart nginx`  
   `$ sudo systemctl restart gunicorn`


1. Rename the prod branch to prod_MMDDYYYY when completed
