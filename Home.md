## Function: solution.m

**Input**: RGB image , im_in (3D uint8 matrix)
\
\
**Output**:
- Binary image marking regions corresponding to nuclei , out (2D logical matrix) 
- Total count of nuclei detected , nr (int)
- Nuclei configuration: Sizes, shapes and brightness, config (struct)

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





