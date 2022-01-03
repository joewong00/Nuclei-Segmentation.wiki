Now that we have the label matrix for our image, we can easily analyse the nuclei and get the properties for each of the nuclei using the function called ```regionprops```. This function returns the measurements for the set of properties for each 8-connected object in the image.

## Size
To calculate the size of each of the nucleus, the property we want is the area, or the number of white pixel of an object(nucleus). It calculates the total number of white pixels in each label and store it in a form of struct. I calculated the maximum, minimum and average size of the nuclei in each image:
1. Image 1
- Maximum : 520
- Minimum : 13
- Average : 125.65
2. Image 2
- Maximum : 943
- Minimum : 13
- Average : 119.16
3. Image 3
- Maximum : 517
- Minimum : 13
- Average : 122.5

## Shapes
As for shape of the nuclei, that can be seen are mostly circles, but not perfect. With the function ```regionprops```, I can find the circularity of each nucleus. The circularity value is computed as (4*Area*pi)/(Perimeter2). For a perfect circle, the circularity value is 1. So the farther away the circularity of a nucleus is to 1, the less circular it is. I also used ```regionprops``` to find the centroid (the centre of mass of object), the major axis length and minor axis length of an object (nucleus). Assuming each nucleus is a circle, the centre of that circle is the centroid, and the diameter can be found by taking the average of major axis length and minor axis length. Here we have the image with nuclei labelled in circles, using the formulae.

## Brightness
For brightness, we can get the intensity of the pixel of each nucleus in the original gray scale image of the nuclei. In this case, the pixel value is in between 0 and 255, with 0 being the darkest and 255 being the brightest.
I can find the pixel index list for each nucleus using ```regionprops```. With the pixel list, I can find
the nucleus position in the original image, analyse its brightness by taking the average pixel
value (0~255) of all the pixel in a single nucleus and store them in an array.
I then also calculated the overall average brightness and the maximum and minimum brightness of the nuclei in each image.
1. Image 1
- Maximum : 193.06
- Minimum : 5
- Average : 57.24
2. Image 2
- Maximum : 160.8
- Minimum : 1.2
- Average : 29.57
3. Image 3
- Maximum : 232.09
- Minimum : 5.23
- Average : 78.43

\
As we can see that image 3 is having the highest brightness of detected nuclei and image 2 ishaving the lowest brightness of detected nuclei.
