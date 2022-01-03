## RGB extract
Since they are all RGB image, these images are represented as a 3D matrix with 3 slices, each slice representing Red, Green and Blue respectively. We can extract the slice (the second slice) corresponding to the green image, which contains only the nuclei. Since it is a 2D matrix, it would be a gray scale image.

## Filtering 1
I used ```imadjust``` to adjusts the image intensity by saturating the bottom 1% and the top 1% of all the pixel values, hence increasing the contrast of the image. Then I used ```imsharpen``` to sharpen the image f1 using unsharp filtering.

## Filtering 2
Then, using ```medfilt2``` filters the image by sorting the pixel values within the mask and take the middle value (median). Median filter is chosen because it is a non-linear filtering, and it seems to preserve the sharp image changes.

## Filtering 3
Then I did top and bottom hat filtering. The top hat filter is taking the image and subtract it with a morphological opening (erosion followed by dilation) of the image, while the bottom hat filter is taking a morphological closing (dilation followed by erosion) of the image and subtract it with the original image, both using some structuring element. The output of the image is taking the original image, adding the top hat filter and subtracting the bottom hat filter, this way the image is more precise and the details of the nuclei are more obvious.

## Binary Conversion
To convert to binary image, I used the function ```imbinarize```, and adaptive threshold values. Threshold is chosen based on local mean intensity in the neighbourhood of each pixel. This way, some really dim nuclei can be detected.

## Binary Filtering 1
These images show the cell wall regions which we don’t want. We know that regions associated to the cell wall that are red in colour, which can be extracted in the first slice of the original image. But I would first remove the noise using median filtering on the first slice, then minus it with the nuclei image we got to get only the cell wall region. I then convert it to binary image using ```imbinarize``` with a global threshold. Then, simply minus our binarized images with the cell wall region. We also need to make sure that after performing the subtraction, we have to make pixels with negative value (when 0 - 1) to become 0 in binary image.

## Binary Filtering 2
I first removed the noise using median filter, and then emphasized each of the nucleus by doing erosion then dilation (opening) on each of the pixel, with another structuring element with a shape disk and radius of 2.


## Distance Transform
Some of the nuclei are merged together. So I implemented the watershed algorithm to separate them. I first invert the logical value of the images (1 becomes 0, 0 becomes 1), now the nuclei are black, and the background is white. Then, I calculated the distance of each black pixel to the nearest white pixel, using distant transform function ```bwdist```. The further away the black pixel is to a nearest white pixel, the larger the value. Then I put a negative sign on the values to create a basin for every object, with the centre being the lowest point of the basin.

## Watershed Algorithm
We can imagine filling these “basins”, each corresponding to an object (nucleus), with water in order to separate them. But this is not perfect, there are small intensity local minima in the basin that will over-separate regions after water-shedding. To remove the minima, we need to suppress the minima in D whose depth is less than some value (2 for example). This can be done using the function ```imhmin```. We can then apply the watershed algorithm using the function watershed to create different segment of region.
\
After getting the segment image, I use logical indexing to compare the segment image to our nuclei image. If there is a 0 in the segment image (a ridge), then the pixel in our nuclei image should be 0 as well. Then there are some small holes within a nuclei that should be filled, so I use ```imfill``` to fill up the holes in the nuclei image.
