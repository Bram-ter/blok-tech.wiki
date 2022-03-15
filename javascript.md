# 🔌 Javascript 

For my JavaScript feature I spend a lot of time thinking how I was gonna realize my progressive enhancement. I had a map API in mind that would get the location of the user and that of more users in the database. And then if the user would visit the map page, a filter would get the person that is the most close by, and has the same hobby as the user. 

This required a lot of thinking to the point I was very confused on how much steps I needed to take. In week 2-3 I asked Danny for help on how to make my feature. He made a scribble on the whiteboard which really helped me get my idea straight.

![Danny Scribble](./img/danny-scribble.jpg)

`Red` Red would be the API’s loaded by the JavaScript. The map and geolocation getting the data that would be visualized into a leaflet.js map.

`Blue` Blue would be info the user gave to the database, like longitude and latitude gotten from a google pop-up.

`Green` And last but not least Green. An input field in HTML for when there was no JavaScript left on the page (or disabled). If the geolocation was not able to be gotten the user could fill in his own credentials and filter on users in the database.

That way there is no JavaScript needed to make the filter system work, and is it a progressive enhancement.

## API's

As seen in my sources I did some research on API’s I could use. I asked all around me, so that’s why there are so many API’s that are different, yet do the same thing basically.

## Sources

#### Get cities
- [Country state city API](https://countrystatecity.in/)

#### Maps
- [Leaflet](https://leafletjs.com/SlavaUkraini/index.html)
- [D3](http://bl.ocks.org/phil-pedruco/7745589)
- [Mapbox](https://www.mapbox.com/)

#### Geolocoding
- [Geolocation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/getCurrentPosition)
- [Postionstack](https://positionstack.com/)
- [Haversine](https://www.npmjs.com/package/haversine)