## Function: solution.m

**Input**: RGB image , im_in (3D uint8 matrix)
\
\
**Output**:
- Binary image marking regions corresponding to nuclei , out (2D logical matrix) 
- Total count of nuclei detected , nr (int)
- Nuclei configuration: Sizes, shapes and brightness, config (struct)

## Getting Binary Nuclei Image
### RGB extract
Since they are all RGB image, these images are represented as a 3D matrix with 3 slices, each slice representing Red, Green and Blue respectively. We can extract the slice (the second slice) corresponding to the green image, which contains only the nuclei. Since it is a 2D matrix, it would be a gray scale image.