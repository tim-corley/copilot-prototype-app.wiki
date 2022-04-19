This project utilizes the [Djoser](https://djoser.readthedocs.io/en/latest/introduction.html) library for account creation & management

### Configuration

After installing dependencies ([details](https://djoser.readthedocs.io/en/latest/getting_started.html)), be sure to add `djoser` to the `INSTALLED_APPS` list within project `settings.py`. The available djoser endpoints are exposed/managed within `server/server/urls.py`. This project is currently setup to use JWTs for authentication.  

### Development

When registering a new user with djoser, an email is sent with a code that will be required for account activation. Thus, we need to run an SMTP email server. To do so, we'll run the [MailHog](https://github.com/mailhog/MailHog) tool within a container and add it to `docker-compose.dev`.

#### Dockerfile

[Docker Hub](https://registry.hub.docker.com/r/mailhog/mailhog/)

```
FROM golang:alpine as builder

RUN apk --no-cache add --virtual build-dependencies \
    git \
  && mkdir -p /root/gocode \
  && export GOPATH=/root/gocode \
  && go install github.com/mailhog/MailHog@latest

FROM alpine:3

RUN adduser -D -u 1000 mailhog

COPY --from=builder /root/gocode/bin/MailHog /usr/local/bin/

USER mailhog

ENTRYPOINT ["MailHog"]
```
This `Dockerfile` can be found within the `mail` directory at project root.

#### Docker-Compose 

Then build the image / run the container using docker-compose

```
...
  mail:
    container_name: mail
    build: ./mail
    stdin_open: true
    tty: true
    working_dir: /home/mailhog
    ports:
      - "1025:1025"
      - "8025:8025"
    depends_on:
      - server
      - db
...

```
This can be found at `docker-compose.dev.yml` within project root.

#### Django Email Settings
Once the MailHog test email server is running (within a container), we need to let our Django project where to find it.

- First, add this snippet to `settings.py`:
```
# EMAIL CONFIG
EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_HOST = "172.21.0.4"
EMAIL_PORT = "1025"
EMAIL_HOST_USER = ""
EMAIL_HOST_PASSWORD = ""
EMAIL_USE_TLS = False
```
The `EMAIL_PORT` value should always be "1025" (it is specified in the docker-compose file as the exposed smtp port). However, the `EMAIL_HOST` value will change each time we stop & re-launch the mail container. To get the current host value, we must get the mail container IP address by doing"
```
docker ps
docker inspect <CONTAINER-ID>
```
Paste in the value found in `NetworkSettings > Networks > IPAddress` as the `EMAIL_HOST` in `settings.py`. The server should then restart. 


### Testing / Usage

Use a tool such as [Postman](https://www.postman.com/product/tools/) to make the following API requests.

1) Register a new user
POST `localhost:8000/auth/users/`
Body:
```
{
 "first_name":"James",
 "last_name":"Smith",
 "username":"j.smith01",
 "email": "j.smith01@email.com"
 "password":"1password!",
 "re_password": "1password!"
}
```

2) Navigate to the MailHog Web UI: `http://0.0.0.0:8025/` to find the account activation email with the required `uid` & `token` needed to verify the account. This information will also be logged to the server console.  
 - uid = "Mg"
 - token = "b3qjy1-f70e671c96e2c8784447a0a682ab0ab8"

3) Activate a user
POST `/auth/users/activation/`
Body:
```
{
 "uid": "Mg",
 "token": "b3qjy1-f70e671c96e2c8784447a0a682ab0ab8"
}
```

4) Login with newly created/activated account
POST `/auth/jwt/create/`
 
 - note the JWT Access Token sent back
 - if using Postman, create a Test: `pm.environment.set("token", pm.response.json().access)`

5) Verify account created & logged-in
GET `/auth/users/me/`
 - add to Headers: `Authorization: JWT {{token}}`

References:
- https://djoser.readthedocs.io/en/latest/index.html#
- https://dev.to/lymaa/authenticate-with-djoser-2kf7
- https://github.com/mailhog/MailHog