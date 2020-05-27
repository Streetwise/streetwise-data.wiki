# Image sources to improve the image quality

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

## Mapillary

* Segmentation API is quite limited, as one has to pay depending on the roads to explore.
* We could go for code to try to clean the images (e.g., detect blurry images, backlight, etc.)

## Google StreetView

* Street View images can be returned in any size up to 640 x 640 pixel
* 7 USD per 1000 API calls
* (a)  No Scraping. Customer will not export, extract, or otherwise scrape Google Maps Content for use outside the Services. For example, Customer will not: (i) pre-fetch, index, store, reshare, or rehost Google Maps Content outside the services; (ii) bulk download Google Maps tiles, Street View images, geocodes, directions, distance matrix results, roads information, places information, elevation values, and time zone details; (iii) copy and save business names, addresses, or user reviews; or (iv) use Google Maps Content with text-to-speech services.