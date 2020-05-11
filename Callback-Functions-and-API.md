## Callback Functions and API (branch: 02-callback-function-api)

In this branch :  

* we look in-depth in callback functions
* use callback function feature to load data from Google geolocation API

Google API geolocation is an API that takes an address and returns the latitude and longitude coordinates. Those coordinates are going to be used by the weather API to produce real-time weather data like the temperature, the forecast, wind speed, humidity, etc.  

### Callback functions

A callback function is a function that is passed as an argument of other functions and is executed after some event happens.

Example :

```js
setTimeout(() => {
    console.log('Inside of callback');
}, 2000);
```

Here we have the callback function `() => { console.log }`

That function is passed as an argument to another function `setTimeout`

And that callback function is executed after some event, here the event is 2 seconds passing (`2000` milliseconds)

The event could be other things. It could be a database query finishes, it could be an http request comes back.

Let's create an experiment with callback function by creating one of our own.  