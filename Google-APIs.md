# Refresh Token

[https://developers.google.com/identity/protocols/OAuth2WebServer](https://developers.google.com/identity/protocols/OAuth2WebServer)

## NodeJS Passport
[https://github.com/jaredhanson/passport/issues/42](https://github.com/jaredhanson/passport/issues/42)
```
passport.authenticate('google', { scope: ['https://www.googleapis.com/auth/userinfo.profile',
                                          'https://www.googleapis.com/auth/userinfo.email'],
                                  accessType: 'offline', approvalPrompt: 'force' });
```