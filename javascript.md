# 🔌 Javascript 

## Concepting

For my JavaScript feature I spend a lot of time thinking how I was gonna realize my progressive enhancement. I had a map API in mind that would get the location of the user and that of more users in the database. And then if the user would visit the map page, a filter would get the person that is the most close by, and has the same hobby as the user. 

This required a lot of thinking to the point I was very confused on how much steps I needed to take. In week 2-3 I asked Danny for help on how to make my feature. He made a scribble on the whiteboard which really helped me get my idea straight.

![Danny Scribble](./img/danny-scribble.jpg)

`Red` Red would be the API’s loaded by the JavaScript. The map and geolocation getting the data that would be visualized into a leaflet.js map.

`Blue` Blue would be info the user gave to the database, like longitude and latitude gotten from a google pop-up.

`Green` And last but not least Green. An input field in HTML for when there was no JavaScript left on the page (or disabled). If the geolocation was not able to be gotten the user could fill in his own credentials and filter on users in the database.

That way there is no JavaScript needed to make the filter system work, and is it a progressive enhancement.

## The code

For the code, I made two JavaScript files. A file for my form validation, and a file for the Geolocation + Leaflet map.

### Name field validation

```js
// Name field validation
const inpObj = document.querySelector('input[name="name"]');
inpObj.addEventListener('keyup', showWarning);

function showWarning() {
    let nameField = inpObj.value;
    const chars = /^[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]*$/;

    if (nameField.match(chars)) {
        document.getElementById('warning').innerText = 'Username cannot contain special characters';
        document.getElementById('warning').style.display = 'block';
    }
    else {
        document.getElementById('warning').innerText = '';
        document.getElementById('warning').style.display = 'none';
    }
}
```
With this code I added validation to my form so that the user cant put special characters into the name field. I firstly specified the input field with a queryselector. Below that I added a line that would make sure that when the user would fill in his name with his keyboard a function would be fired. That function would look at the inputted characters, and check if one of the characters inside the `chars` variable is present in the input. If a character form the string is present, fill in the html element with the `#warning` id with content and give it a `display:block` so it shows. And otherwise do the opposite and remove the content again and make it hidden.

### Geolocation and Leaflet map

```js
/* Select input/label elements */
const latitudeField = document.querySelector('input[name="lat"]', 'label[for="lat"]');
const longitudeField = document.querySelector('input[name="lon"]', 'label[for="lon"]');
const latLabel = document.querySelector('label[for="lat"]');
const lonLabel = document.querySelector('label[for="lon"]');

/* Init geolocation */
navigator.geolocation.getCurrentPosition(function(location) {
  const myLocation = new L.LatLng(location.coords.latitude, location.coords.longitude);
  
  /* Set lat and lon to geolocation choords */
  const lat = location.coords.latitude;
  const lon = location.coords.longitude;

  /* Check if page contains the class .formpage */
  if (document.body.classList.contains('formpage')) {
  /* Fill field value to geolocation choords */
  latitudeField.value = lon;
  longitudeField.value = lat;
  }

  /* Check if page contains the class .hobbymap */
  if (document.body.classList.contains('hobbymap')) {

     /* Init leaflet map with the lat lon of the user */
    const map = L.map('map').setView(myLocation, 13)
    L.tileLayer('https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token=pk.eyJ1IjoiYnJhbXRlciIsImEiOiJjbDBqb3hraXowY2l0M2NxdDdtbHl1Y2hlIn0.PWAp8l3jQZhXJYMrG-_v2Q', {
    maxZoom: 18,
    id: 'mapbox/streets-v11',
    tileSize: 512,
    zoomOffset: -1,
    accessToken: 'pk.eyJ1IjoiYnJhbXRlciIsImEiOiJjbDBqb3hraXowY2l0M2NxdDdtbHl1Y2hlIn0.PWAp8l3jQZhXJYMrG-_v2Q'
    }).addTo(map);

    /* Get lonlat variable from EJS template and add/replace some characters */
    const splitString = "[" + lonlat.replace(/,\s*$/, "") + "]";
    /* Parse the changed variable */
    const makeArray = JSON.parse(splitString);

    /* Set marker at user location */
    let marker = L.marker(myLocation).addTo(map);

    /* Loop through the array and return every line as a leaflet marker */
    for (var i = 0; i < makeArray.length; i++) {
     marker = new L.marker(makeArray[i])
     .addTo(map);
    }
  }
});
```
For the following code I wanted to load a map with markers of users in the database. I first required all the inputs and labels of the lon and lat fields as global variables. After that I iniatiated the geolocation function where I put in things like the map and markers. I first set lat and lon variables that I fill with the lat and lon of the current user with geolocation, these are used on the formpage. I use these variables to fill the invisible inputs with the user his lat and lon. Then comes the code for the map, this code only gets initiated on the page with the map. Under this I get the code from the EJS template and inside a variable I replace some characters to make it look more like an array. After that I parse it into an JSON object. This way the map sees it as a correct object to set markers with. And lastly I set the marker of the user and use a loop to set markers on the map for each value in the array of the array I just changed.

## API's and sources

As seen in my sources I did some research on API’s I could use. I asked all around me, so that’s why there are so many API’s that are different, yet do the same thing basically.

#### Get cities
- [Country state city API](https://countrystatecity.in/)
I ended up not using this api because I did not need cities in the end, which I at first thought I would need.

#### Maps
- [Leaflet](https://leafletjs.com/SlavaUkraini/index.html)
Leaflet was the map api i ended up using. It quite easy to use and doenst require a lot of code.

- [D3](http://bl.ocks.org/phil-pedruco/7745589)
This map api was the map Sjoerd recommended to me at a feedback session. It's a complicated map api with a lot of possibilities. So I thought it was a bit to much for my level, and decided to just pick leaflet because it was easier.

- [Mapbox](https://www.mapbox.com/)
I ended up not doing much with mapbox, I only used it to get an api key for my leaflet map.

#### Geolocoding
- [Geolocation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/getCurrentPosition)
I used geolocation to get the lon and lat of the person using the app.

- [Postionstack](https://positionstack.com/)
Positionstack got recommended to me by Victor, the studentassistent. Since I already made use of geolocation I decided to not look further into it.

- [Haversine](https://www.npmjs.com/package/haversine)
I heard Sybren and Laiba talk about this and looked if I could implement this, but in the end I did not do anything with it.