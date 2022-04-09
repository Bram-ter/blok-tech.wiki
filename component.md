# 🔩 Progressive Enhancement

My application is made out of a couple of pages. 2 of the most important pages are the page with the form, and the map. 

## Hobby Form

The form page is probably the most important page of the application. In this page the user needs to fill in his data in order for the app to match him/her with other people in the environment. The form gets the following data of the user:

- Name of the user
- Their favorite hobby
- Their current region
- Their age 

## Hobby Map

Next up is the map. The functionality of this map would be seeing if there are people near you that have the same hobby, while also seeing them directly near you.  

The map was loaded in with the [Leaflet](https://leafletjs.com/SlavaUkraini/index.html) API. Of course `your.access.token` needs to be an actual access token. 

```js
const map = L.map('map').setView([52.3724724, 4.9006668], 18);

L.tileLayer('https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token=[your.leaflet.access.token]', {
    maxZoom: 18,
    id: 'mapbox/streets-v11',
    tileSize: 512,
    zoomOffset: -1,
    accessToken: 'your.mapbox.access.token'
}).addTo(map);
```

## Hobby map without JavaScript

Without this map I would need a form that would accomplish the same thing as the map for my progressive enhancement. The only downside to it would be that it was not so user friendly because not every user knows it’s longitude and latitude out of his head.

```html
<form action="/searchresults" id="latlonform" method="post">
    <fieldset>
        <legend>Fill in your latitude and longitude</legend>

        <label for="name">Your name</label>
        <input type="text" name="name" required>
        <label for="lat">Latitude</label>
        <input type="number" step="any" name="lat" required>
        <label for="lon">Longitude</label>
        <input type="number" step="any" name="lon" required>

        <input type="submit" value="Submit">
    </fieldset>
</form>
```
So I made this simple form that would make the user give his lon/lat and post that to it's own database collection. I also made it so that this form only gets loaded when JavaScript is disabled for the user with a `<noscript>` tag as seen in the code below.

```ejs
<%- include ("./partials/head.ejs") %>
<body class="hobbymap">
    <%- include ("./partials/header.ejs") %>
    <main>
        <div id="hobbyMap" class="wrapper">
            <h1>Hobby map</h1>
            <div id="map"></div>
        </div>
        <noscript>
            <style>
                #hobbyMap {
                    display: none;
                }
            </style>
            <%- include ("./partials/latlonform.ejs") %>
        </noscript>
    </main>
    <script>
        var lonlat = '<% people.forEach(function(item){ %> [<%= item.lon %>, <%= item.lat %>],<% }) %>';
    </script>
    <%- include ("./partials/footer.ejs") %>
    <%- include ("./partials/map-scripts.ejs") %>
</body>
</html>
```
