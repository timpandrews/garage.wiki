**Command to access project droplet using SSH & doctl**  
`$ doctl compute ssh garage1 --ssh-user rocket`

* [How To Use Doctl, the Official DigitalOcean Command-Line Client](https://www.digitalocean.com/community/tutorials/how-to-use-doctl-the-official-digitalocean-command-line-client)   
* [Setting up Django with Postgres, Nginx, and Gunicorn on Ubuntu 22.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-22-04)   
* [UDEMY - Python Django Dev to Deployment](https://www.udemy.com/course/python-django-dev-to-deployment/learn/lecture/12056508#overview)

**Command that might be usefull**  
`$ sudo systemctl start gunicorn.socket`   
`$ sudo systemctl enable gunicorn.socket`   
`$ sudo systemctl status gunicorn.socket`  

`$ sudo systemctl daemon-reload`  
`$ sudo systemctl restart gunicorn`  
`$ sudo systemctl restart nginx`

`$ sudo systemctl daemon-reload; sudo systemctl restart gunicorn; sudo systemctl restart nginx`

_Changes to requirements.txt_  
`$ pip install -r requirements.txt`

_Logs_  
`$ sudo journalctl -u gunicorn.socket`  
`$ sudo journalctl -n 100 -u gunicorn -f`  
     _Where -n indicates the number of lines you'd like to see from the tail of the log, and -f specifies that you'd like to follow the log as it changes._

`$ sudo tail -F /var/log/nginx/error.log`   
`$ sudo tail -F /var/log/nginx/access.log`  

_Config Files_  
`$ sudo nano /etc/systemd/system/gunicorn.socket`  
`$ sudo nano /etc/systemd/system/gunicorn.service`  
`$ sudo nano /etc/nginx/sites-available/garage`  
`$ sudo nano /etc/nginx/nginx.conf`   


