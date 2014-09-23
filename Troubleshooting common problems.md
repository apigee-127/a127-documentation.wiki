
## Troubleshooting tips

This topic lists common problems that you may encounter when using Apigee-127 and their solutions.

* **Incorrect or expired keys**

A possible source of error is using incorrect or expired app keys in your configuration. Make sure, for example, that your Twitter credentials are current.

* **Use of bodyParser() method when parsing a request body**

If your app needs to parse a request body, be sure to place the bodyParser() before including the Apigee-127 middleware. Here is the recommended pattern:

```javascript
var a127 = require('a127-magic');
var express = require('express');
var app = express();
app.use(express.bodyParser()); // Call this before including the a127.middleware()
app.use(a127.middleware());
app.listen(process.env.PORT || 10010);
```
    
* **Error stating that node_modules is too big when you deploy to Apigee Edge**

If you receive an error like this, use the `-r` option with `a127 project deploy` command. When this flag is set, the deployment tool ([apigeetool](https://www.npmjs.org/package/apigeetool)) does not ZIP and upload the contents of node_modules; rather, it runs `npm` on Apigee Edge. 
