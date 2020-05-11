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

The event could be other things. It could be a database query finishes, it could be an HTTP request comes back.

Let's create an experiment with callback function by creating one of our own.  

### use callback function feature to load data from Google geolocation API

The request that we will be making to the google geolocation API can be simulated in a browser before we can use it in NODEJS.

1. Open your favorite web browser
2. type the following URL in the address bar `https://maps.googleapis.com/maps/api/geocode/json?address=3132%20HEALTH%20SCIENCES%20BLDG%20NORFOLK,%20VA%2023529`
3. When you hit enter you get this JSON message displayed in the browser
 ```json
{
    "error_message": "You must use an API key to authenticate each request to Google Maps Platform APIs. For 
        additional information, please refer to http://g.co/dev/maps-no-account",
    "results": [ ],
    "status": "REQUEST_DENIED"
}
````
This message signifies that you don't have a public API key. Take a minute and go this google address: [https://cloud.google.com/maps-platform#get-started](https://cloud.google.com/maps-platform#get-started) where you can create a Google API and Service account and obtain a public API key

4. Go over and retype the  previous URL in the address bar but this time append your freshly obtain public key like this &key=<freshly obtained public key>


