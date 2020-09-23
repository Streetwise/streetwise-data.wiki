The scoring process consists of the following main steps:

1. Image crawling
2. Perceived safery score calculation 
3. TrueSkill score computation
4. Result export

## 1. Image Crawling 

All images within a bounding box over an area are retrieved in a resolution of 320 x 320 pixels. Besides the images, related metadata is recorded in a CSV file. Later these images are stored in a bucket and are used in the next steo.

## 2. Perceived safery score calculation 

A script that makes use of a pre-trained neural network (see [1]) is used to predict the perceived safety score of a certain place within a city.
The NN model compares pairs of images and estimates which one is taken in the safest place. 

## 3. TrueSkill score computation

Once it's been determined which images are perceived as safer, the TrueSkill score is computed [2], using the TrueSKill package [3]. 

## 4. Result expor
The results of the scoring are exported in GeoJSON format [4].

# Streetwise scoring

This information is then used to compute the TrueSkill score  using the TrueSkill package . The results are then exported in the GeoJSON format. Bellow an example of the output; the field score corresponds to the computed safety score.

`{"type": "FeatureCollection", 
          "features": [{"type": "Feature", "properties": {"name": "IMhmeb8pBezZTV30U9501Q", "score": 32.818767084311446}, 
                                                          "geometry": {"type": "Point", "coordinates": [8.305463, 47.045665]}}, 
                       {"type": "Feature", "properties": {"name": "JMq6Z4SQVe54efmxj-9R_g", "score": 41.01530207121058}, 
                                                           "geometry": {"type": "Point", "coordinates": [8.3056482, 47.0457015]}}]
  }`

### References

[1] https://github.com/Streetwise/streetwise-data/wiki/MachineLearning

[2] Herbrich, R., Minka, T. and Graepel, T., 2007. TrueSkill™: a Bayesian skill rating system. In _Advances in neural information processing systems_ (pp. 569-576).

[3] https://trueskill.org/

[4] https://geojson.org/