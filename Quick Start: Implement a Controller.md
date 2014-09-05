'use strict';

var util = require('util');
var request = require('request');

module.exports = {
  weather: weather
}

function weather(req, res) {
  var city = req.swagger.params.city.value;
  var url = "http://api.openweathermap.org/data/2.5/weather?q="+city+"&units=imperial";
  console.log('Executing request: '+url);
  request.get(url).pipe(res);
  };