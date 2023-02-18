_This feature is undergoing work currently so guide may be outdated_


The Heightmap Erosion tool applies Hydraulic Erosion to the Heightmap data, this is performed on a scaled down version of the Image (cropped 1024x1024) as the simulation cannot run on larger images.

 The Tile number is currently not functional but will allow the simulation to be performed on tiles of the full image, which runs much faster than the full size

Heightmap Erosion tool currently requires some level of manual fix up with the output, so can't really be used in a fully automated way currently. My suggested method is to scale back up to 4096x4096 using an image manipulation tool, add a layer of noise with around 8% opacity set to multiply with layer below, then use the original heightmap to define coastlines by setting the value as a constant low value.