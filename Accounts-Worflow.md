Using Djoser & customer user model for account creation / management

# Onboarding Flow (be sure to have django server and email server running):

## 1) Register a new user
POST `localhost:8000/auth/users/`

## 2) Find activation email body in console and locate url (w/ `uid` & `token` data)
```
"Raw": {
    "From": "webmaster@localhost",
    "To": [
      "user03@demo.com"
    ],
    "Data": "Content-Type: multipart/alternative;\r\n boundary=\"===============6621344135561120637==\"\r\nMIME-Version: 1.0\r\nSubject: Account activation on localhost:8000\r\nFrom: webmaster@localhost\r\nTo: user03@demo.com\r\nDate: Mon, 11 Apr 2022 21:34:49 -0000\r\nMessage-ID: \u003c164971288917.77.13183213816704314849@33c5a3a1ec7f\u003e\r\n\r\n--===============6621344135561120637==\r\nContent-Type: text/plain; charset=\"utf-8\"\r\nMIME-Version: 1.0\r\nContent-Transfer-Encoding: 7bit\r\n\r\nYou're receiving this email because you need to finish activation process on localhost:8000.\r\n\r\nPlease go to the following page to activate account:\r\nhttp://localhost:8000/activate/Mg/b3qjy1-f70e671c96e2c8784447a0a682ab0ab8\r\n\r\nThanks for using our site!\r\n\r\nThe localhost:8000 team\r\n--===============6621344135561120637==\r\nContent-Type: text/html; charset=\"utf-8\"\r\nMIME-Version: 1.0\r\nContent-Transfer-Encoding: 7bit\r\n\r\n\u003cp\u003eYou're receiving this email because you need to finish activation process on localhost:8000.\u003c/p\u003e\r\n\r\n\u003cp\u003ePlease go to the following page to activate account:\u003c/p\u003e\r\n\u003cp\u003e\u003ca href=\"http://localhost:8000/activate/Mg/b3qjy1-f70e671c96e2c8784447a0a682ab0ab8\"\u003ehttp://localhost:8000/activate/Mg/b3qjy1-f70e671c96e2c8784447a0a682ab0ab8\u003c/a\u003e\u003c/p\u003e\r\n\r\n\u003cp\u003eThanks for using our site!\u003c/p\u003e\r\n\r\n\u003cp\u003eThe localhost:8000 team\u003c/p\u003e\r\n--===============6621344135561120637==--",
    "Helo": "33c5a3a1ec7f"
  }

```
 - uid = "Mg"
 - token = "b3qjy1-f70e671c96e2c8784447a0a682ab0ab8"

## 3) Use these values within the body to a POST `/auth/users/activation/` call

## 4) Once activated, login: POST `/auth/jwt/create/`
 - note the JWT Access Token sent back
 - if using Postman, create a Test: `pm.environment.set("token", pm.response.json().access)`

## 5) Verify account created & logged in with: GET `/auth/users/me/`
 - add to Headers: `Authorization: JWT {{token}}`


References:
- https://djoser.readthedocs.io/en/latest/index.html#
- https://dev.to/lymaa/authenticate-with-djoser-2kf7
- https://github.com/mailhog/MailHog