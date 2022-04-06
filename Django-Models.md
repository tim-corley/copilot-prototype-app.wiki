Before adding models, first create a new app within the project:

`$ python manage.py startapp <APP-NAME>` 

If running in Docker container:
```
$ docker exec -it <CONTAINER-ID> bash
root@689db3e0f22c:/src# ls
Dockerfile  manage.py  migrations.sh  requirements.txt	server	static	tools
root@689db3e0f22c:/src# python manage.py startapp <APP-NAME>
```