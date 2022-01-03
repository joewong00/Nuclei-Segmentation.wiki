## Function: solution.m

**Input**: RGB image , im_in (3D uint8 matrix)
\
\
**Output**:
- Binary image marking regions corresponding to nuclei , out (2D logical matrix) 
- Total count of nuclei detected , nr (int)
- Nuclei configuration: Sizes, shapes and brightness, config (struct)

## Counting Nuclei
I use the function ```bwlabel``` to count the objects in the binary image. ```bwlabel``` function returns 2 output, the label matrix that contains the 8-connected objects found in the binary image, and the total number of connected objects found, which in this case is the total number of nuclei we have. We will have to assume that connected objects are counted as one nucleus even there should be more than 1.

## Nuclei Analysis
Now that we have the label matrix for our image, we can easily analyse the nuclei and get the properties for each of the nuclei using the function called ```regionprops```. This function returns the measurements for the set of properties for each 8-connected object in the image.

### Size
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

### Shapes
As for shape of the nuclei, that can be seen are mostly circles, but not perfect. With the function ```regionprops```, I can find the circularity of each nucleus. The circularity value is computed as (4*Area*pi)/(Perimeter2). For a perfect circle, the circularity value is 1. So the farther away the circularity of a nucleus is to 1, the less circular it is. I also used ```regionprops``` to find the centroid (the centre of mass of object), the major axis length and minor axis length of an object (nucleus). Assuming each nucleus is a circle, the centre of that circle is the centroid, and the diameter can be found by taking the average of major axis length and minor axis length. Here we have the image with nuclei labelled in circles, using the formulae.

### Brightness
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

## Evaluations
### Strengths
1. Median filter
Doing well in filtering image spatially. It removes a lot of ‘salt’ noise of the image especially after we converted it to binary.

2. Top and bottom hat filter
It is a very good filter in enhancing the image, in this case the nuclei. It helps to enhance the details of the nuclei and make it more visible.

3. Binary image conversion
```imbinarize``` has a features in which the threshold can be chosen adaptively. That is, threshold value is based on the mean intensity of the neighbourhood of that pixel. This way, some really dim nuclei can be seen after converting to binary image.

4. Watershed algorithm
It is a very good algorithm to separate nuclei. Some nuclei that are merged together can be clearly seen separated after applying this algorithm.

5. Region props
Region props is a very good function to analyse labelled binary image. It allows us to find the area, the shape (the centroid and axis lengths), and the pixel index of an object.

### Weaknesses
1. Median filter
Some of the ‘salt’ noise in the background is too big. It is not enough to remove just by using median filter, so they will be mistakenly taken as nuclei.

2. Binary image conversion
In the gray scale image, it can be clearly seen that some nuclei behind are dimmer than the one in front , some are even stacked on top of each other. After converting it to binary image, they are taken as one. So clearly that by just counting connected objects in the binary image, we missed out a lot of nuclei that are hidden behind.

3. Watershed algorithm
Some nuclei are still merged after applying this algorithm. Using distance transform watershed is not good enough to separate the nuclei as they might be too close to each other.

4. Region props
Every connected objects are taken into account, which means some small noise will be considered as nuclei and some of the nuclei are also merged together due to the weakness in the watershed algorithm. This will greatly affect the analysis we do on the nuclei.

5. Circularity 
An object’s circularity should not be larger than 1, but we are getting some objects having circularity larger than 1, this is due to some of the objects are too small and the way regionprops find the circularity is inconsistent.

### Improvements
1. Binary image conversion
Needs to be able to separate merged nuclei to individual nuclei after converted to binary image.

2. Region props
Ignore small objects and anomalies.

3. Circularity
We can ignore the objects that are too small (3 by 3) as those are mainly noises, or not significant to be counted as nuclei. This way, the circularity will not be larger than 1.

## Video Demonstration
[video demonstration](https://youtu.be/MQabLJkp8c0)
* English subtitle is available in case for un-clear speech





