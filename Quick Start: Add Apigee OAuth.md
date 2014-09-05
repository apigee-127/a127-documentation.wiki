# Adding OAuth 2.0 security using Apigee 127

OAuth volos follows a similar pattern as the quota and caching modules.
* First, add the `volos-oauth-apigee`, module you dependencies in `package.json`:
```json
    "dependencies": {
         "express": "",
         "a127-magic": "",
         "volos-oauth-apigee": ""
    }
```
**Note:**  You can also use a OAuth implementation with Redis. More information [here](https://github.com/apigee-127/volos).

* Run, `npm install`.

* Now, add the following lines to `app.js` to use the volos OAuth middleware:
```javascript
    var oauth = a127.resource('oauth2');
    app.use(a127.middleware());
    app.get('/authorize', oauth.expressMiddleware().handleAuthorize());
    app.post('/accesstoken', oauth.expressMiddleware().handleAccessToken());
    app.post('/invalidate', oauth.expressMiddleware().invalidateToken());
    app.post('/refresh', oauth.expressMiddleware().refreshToken());
```

* Execute `a127 project edit` to open up the Swagger editor.

* In the Swagger configuration file, add OAuth under `x-volos-resources` as well as the necessarry Apigee configurations under `x-a127-config`:
 
```yaml
        x-a127-config:
          apigeeProxyKey: &apigeeProxyKey CONFIGURED
          apigeeProxyUri: &apigeeProxyUri CONFIGURED
        x-volos-resources:
          oauth2:
            provider: volos-oauth-apigee
            options:
              key: *apigeeProxyKey
              uri: *apigeeProxyUri
              validGrantTypes:
                - client_credentials
                - authorization_code
                - implicit_grant
                - password
              passwordCheck:
                helper: volos
                function: passwordCheck
            paths:
              note: these will be placed in the paths section
              authorize: /authorize
              token: /accessToken
              invalidate: /invalidate
              refresh: /refresh
```

* Next, we will have to implement the `passwordCheck` function in `api/helpers/volos.js`:
```javascript
    module.exports.passwordCheck = passwordCheck;

    function passwordCheck(username, password, cb) {
      // Implement as necessary
      var passwordOk = (username === 'scott' && password === 'apigee');
      cb(null, passwordOk);
    }
```

* Finally, apply the authorizations in the needed paths in the swagger configuration:
```yaml
    /weather:
        x-swagger-router-controller: weather
        x-volos-authorizations:
          oauth2: {}
```

* Before running the app, you have to ensure `apigeeProxyKey` and `apigeeProxyUri` are properly set. To set these:
```bash
    a127 account setValue apigeeProxyKey CONSUMERKEY
    a127 account setValue apigeeProxyUri PROXYURI
```
where:

 - CONSUMERKEY is the Consumer Key for the developer app that was created on Apigee Edge through the UI or using the `volos-management` module.

 - PROXYURI is `https://ORG-ENV.apigee.net/apigee-remote-proxy`, where ORG is your organization name on Apigee Edge, and ENV is the environment where the proxy is deployed. For example:
    ` https://jdoe-test.apigee.net/apigee-remote-proxy`
