# Quick Start: Add Apigee Analytics

* Copy the `apigee` and `common` folders to node_modules in your application base.
* Run npm install in `apigee/`
* Create a new instance of ApigeeAnalytics and then call the useAnalytics method which returns an Express middleware:
```		
        var analytics = require('apigee');
	    var analytics = apigeeAnalytics.create({
		    key: process.env.APIGEE_KEY,
		    uri: process.env.APIGEE_URI,
		    flushInterval: 50,
		    recordLimit: 1000,
		    proxy: "analyticsproxy"
		});
		var middleware = analytics.expressMiddleWare().useAnalytics();    
		app.use(middleware);
```
The options that can be passed in to create an apigeeAnalytics object are:
* key: Apigee Key
* uri: Apigee remote proxy URI	
* recordLimit: Max number of records to be stored in memory
* proxy: Proxy to be associated with the analytics	
* flushInterval: Analytics records are uploaded to Apigee every <flushInterval> records.
