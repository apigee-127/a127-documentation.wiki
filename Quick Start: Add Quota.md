# Adding a Quota using Apigee 127

An API quota specifies the number of request messages that an app is allowed to submit to an API over the course of a time unit of hours, minutes, or days. 

[Volos.js](https://github.com/apigee-127/a127-documentation/wiki/Understanding-Volos.js) provides the middleware required to add a quota to your Apigee 127 API. 

Adding a Quota using Volos.js is as simple as adding a few lines of YAML in your Swagger document!

* First, update your `package.json` file in your project to include the `volos-quota-memory": ` module under 
  
```json
        "dependencies": {
             "express": "",
             "a127-magic": "",
             "volos-quota-memory": ""
        }
```
  **Note:**  You can also use a quota implementation that uses Redis or Apigee as its provider. More information [here](https://github.com/apigee-127/volos).
* Run, `$ npm install`. 

* Execute `$ a127 project edit` to open up the Swagger editor.

* In the Swagger configuration file, under `x-volos-resources`, add the following to enable an in-memory quota provider named 'quota' that you refer to later:
```yaml
        quota:     
            provider: volos-quota-memory
            options:
                timeUnit: minute
                interval: 1
                allow: 2 
```
* Finally, use `x-volos-apply` to apply this policy to the paths you want to enforce quotas on, referencing the resource you defined in the previous step:
```yaml
        paths:     
            /hello:
                x-swagger-router-controller: hello_world
                x-volos-authorizations: {}
                x-volos-apply:
                    quota: {}
```
Now, try running the app as in the [quickstart](https://github.com/apigee-127/a127-documentation/wiki/Quick-start) and try using the example curl command thrice:
```bash
        $ a127 project start
        $ curl http://localhost:10010/hello\?name\=Me 
        $ curl http://localhost:10010/hello\?name\=Me 
        $ curl http://localhost:10010/hello\?name\=Me 
          Error: exceeded quota<br> &nbsp; &nbsp;at...
```
The quota policy will only allow the first two requests per minute. From the third request onwards, you will get an error saying that the quota was exceeded.

You can also add [caching](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Caching), [OAuth](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Apigee-OAuth), [analytics](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Apigee-Analytics), and [deploy to Apigee](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Deploy-To-Apigee-Edge).
