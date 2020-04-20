The images were collected from Mapillary.

## Script Dependencies

- [pymapillary](https://github.com/khmurakami/pymapillary)
- [libgeohash](https://pypi.org/project/libgeohash/)
- [dotenv](https://pypi.org/project/python-dotenv/)

## Process
1. Geohashes in Level 7 over the main cities and rural areas of the Metropolitan area Zurich are selected.
2. Image resolution (1024) and their capture date  (from 2015) are set. 
3. The bounding box of each geohash is obtained (coordinates W-S-E-N) 
5. Mapillary sequences are queried by each bounding box. We obtain 10 sequences pear each call.  
6. The images of each sequence are extracted in steps of 15 to avoid having many images from the same places. 
5. The image is saved and also data about the Mapillary ID, coordinates, canton, sequence ID, angle in which the photo was taken and if the image was taken as a panoramic picture.