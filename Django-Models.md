Before adding models, first create a new app within the project:

`$ python manage.py startapp <APP-NAME>` 

If running in Docker container:
```
$ docker exec -it <CONTAINER-ID> bash
root@689db3e0f22c:/src# ls
Dockerfile  manage.py  migrations.sh  requirements.txt	server	static	tools
root@689db3e0f22c:/src# python manage.py startapp <APP-NAME>
```

NOTE: when creating a new app from within a docker container, it sets permissions & group to `root`. This may cause issues locally, such as inability to save changed. To fix, update app directory permissions/group after it is created:
`sudo chown -R $user:$user <APP-NAME-DIR>`