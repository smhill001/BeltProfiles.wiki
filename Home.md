Welcome to the BeltProfiles wiki!

This repo contains software for automated, uniform analysis of the meridional structure of Jupiter's and Saturn's bands. It works under several premises:
1. Compressing two dimensional (variation of albedo with longitude and latitude) information into a single dimension (latitude only) will reveal otherwise difficult to detect meridional structure
2. Using an automated procedure, essentially 1-dimensional edge detection, observations from multiple epochs will be free of bias due to either human observation or longitudinal variations, thus making annual comparisons more valuable.
3. Even images with non-linear response can be directly compared to other non-linear and linear scaled images since the fundamental point of maximum slope should not change with response curve. *This premise needs to be validated!*
4. Using data transformed from an image to a cylindrical map does not impede the analysis

Future work includes adding more observations of Jupiter and Saturn, evaluation of a parabolic fit to maximum gradient versus the current nearest neighbor and experimentation with different smoothing boxes to isolate variations at different spatial scales.