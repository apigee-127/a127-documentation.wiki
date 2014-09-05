##Implementing an API controller

* Now we can go ahead and implement the actual controller by creating a file called `weather.js` in the `api/controllers` folder.

* The `weather.js` file should contain a function that will take in request and response objects, query the Open Weather Map API using the city query parameter and return the current weather conditions. Open Weather returns a JSON object. Finally, we also need to export this function so that it is available to the outside world. We will use the `request` library to make the request. So, add it to `package.json`:
  ```javascript
    "dependencies": {
      "request": ""
    },
  ```
  The `getWeatherByCity` function should look as follows:
    ```javascript
    'use strict';
    
    var util = require('util');
    var request = require('request');
    
    module.exports = {
      getWeatherByCity: getWeatherByCity
    }
    
    function getWeatherByCity(req, res) {
      var city = req.swagger.params.city.value;
      var url = "http://api.openweathermap.org/data/2.5/weather?q="+city+"&units=imperial";
      console.log('Executing request: '+url);
      request.get(url).pipe(res);
    };
    ```
* Try running the program by executing `a127 project start` and use the following curl command:
  
  ```bash
    curl http://localhost:10010/weather\?city\=San%20Jose,CA
  ```

## <a name="nextstep"></a>Next steps
After implementing the controller, you can [add caching](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Caching) to the path, [use a quota](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Quota), or [apply OAuth](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Apigee-OAuth). You can also go ahead an [deploy it to Apigee Edge](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Deploy-To-Apigee-Edge) or [start using analytics](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Apigee-Analytics).