Welcome to the Enlight-Image wiki!


The problem of enlightening of shaded images. Two ways were tried to solve this problem;

**Solution 1:** Firstly, image color space was converted from RGB to HSV. All pixels in the image are scanned to find the least valuable pixel. The average pixel value of the image is calculated by subtracting those with the lowest pixels. The average pixel value found is replaced by the value on the HSV color scale.

![]( https://github.com/mervedadas/Enlight-Image/blob/master/wiki/enlight-1.jpg)

**Solution 2:** Firstly, image color space was converted from RGB to HSV. Two matrices as lower and upper were decided for masking by an empirical method. Masking was performed with these two matrices. Then the image masked with the original image was processed with the bitwise and operator. 

![](https://github.com/mervedadas/Enlight-Image/blob/master/wiki/enlight-2.jpg)



