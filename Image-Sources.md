Discussion of alternative data/image sources to improve overall image quality in the Streetwise project.

## Mapillary

This is our initial and preferred provider, with whom we are exploring additional options and strategies, e.g.

* Segmentation API is quite limited, as one has to pay depending on the roads to explore.
* We could go for code to try to clean the images (e.g., detect blurry images, backlight, etc.)

In our interaction with their engineering team, they mentioned:

1. There is no filter for dark or blurry images. We have future plans to be able to filter by several quality scores we are trying to evaluate with machine learning.
2. I would think a custom filter could do this but we have nothing automatic. A spatial query for images located beyond a certain distance from known building locations in OpenStreetMap or Swiss Open Data could be the way to go.
3. You'd have to do a spatial query based on the images being near a motorway geometry but again nothing automatic.
4. Interest in developing the community in Switzerland (see [SBB case study](https://drive.google.com/file/d/12w-HvBtJ9mCKk3_hAcGz2C5zL2jEWK4c/view) and [Map the Alps](https://blog.mapillary.com/update/2018/09/24/map-the-alps-with-here-and-mapillary.html))

## Wikimedia

* Most of them in high quality, geolocalized.
* Hard to get images only about the city, there are tags but sometimes they don't describe  the image correctly. For example [this image](https://commons.wikimedia.org/w/index.php?search=zurich&title=Special:Search&go=Go&ns0=1&ns6=1&ns12=1&ns14=1&ns100=1&ns106=1#/media/File:Z%C3%BCrich_(Schweiz)_--_2011_--_1396.jpg) is tagged as city hall.
* [API](https://www.mediawiki.org/wiki/API:Allimages)

## Flicker

* High quality, but mostly for only beautiful places.
* Nor properly geolocalized, they are tagged for example in Zurich but we don't know the exact place where they were taken.
* Not all of them are open/free of use. 
* [API](https://www.flickr.com/services/api/)

## 360.here
* Commercial use only.

## StreetSide
* No pictures in Switzerland.
* [API](https://www.bing.com/api/maps/sdk/mapcontrol/isdk/setviewtostreetside)

## OpenStreetCam
* Less images than Mapillary, similar quality. 
* [API](https://wiki.openstreetmap.org/wiki/API)

## Google StreetView

* Street View images can be returned in any size up to 640 x 640 pixel
* 7 USD per 1000 API calls
* (a)  No Scraping. Customer will not export, extract, or otherwise scrape Google Maps Content for use outside the Services. For example, Customer will not: (i) pre-fetch, index, store, reshare, or rehost Google Maps Content outside the services; (ii) bulk download Google Maps tiles, Street View images, geocodes, directions, distance matrix results, roads information, places information, elevation values, and time zone details; (iii) copy and save business names, addresses, or user reviews; or (iv) use Google Maps Content with text-to-speech services.

# Further reading

- [Discussion on OSM forum](https://forum.openstreetmap.org/viewtopic.php?id=65817)
- [State of Mapillary](https://www.researchgate.net/publication/338099426_The_State_of_Mapillary_An_Exploratory_Analysis) (2019) Dawei Ma et al