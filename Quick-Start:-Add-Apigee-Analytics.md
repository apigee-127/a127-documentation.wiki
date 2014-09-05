# Quick Start: Add Apigee Analytics

* Add `volos-analytics-apigee` to your dependencies:
* Execute: `npm install `
* Open up the swagger editor by running `a127 project edit`  and add analytics to `x-volos-resources`:
  
  ```yaml
  analytics:
    provider: "volos-analytics-apigee"
    options:
      key: *apigeeProxyKey
      uri: *apigeeProxyUri
      proxy: WeatherExample,
      bufferSize: 100,
      flushInterval: 10,
      batchSize: 10
  ``` 
  The options that can be passed in are apigeeAnalytics object are:
   * bufferSize: Max number of records to be stored in memory.
   * proxy: Proxy to be associated with the in the analytics UI.
   * flushInterval: Analytics records are uploaded to Apigee every <flushInterval> records.
   * bathchSize: Number of analytics records sent to Apigee in each batch.

* Finally, add analytics to each path you want analytics for:
  ```yaml
  /weather:
    x-swagger-router-controller: weather
    x-volos-authorizations:
      oauth2: {}
    x-volos-apply:
      analytics: {}
  ```
* Run the application as before, by executing `a127 project start`. Test the program using curl:
 ```bash
  curl http://127.0.0.1:10010/?city
 ```