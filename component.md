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

