A neural network can learn a mapping from (x, y) coordinates to pixel brightness. To get an intuitive understanding of how that would work, feel free to visit http://playground.tensorflow.org and play around. Select "Regression" in the "Problem type" dropdown menu.

Let's use the following greyscale image as example:

```python
image = [
    [0, 130, 255],
    [40, 170, 255],
    [80, 210, 255]
]
```
In this image, the top left pixel is black, the center pixel is grey and the rightmost pixels are white. A neural network can learn to represent this image.

This gives us the following mapping from coordinates to pixel brightness values:
```
(0, 0) => 0
(1, 0) => 130
(2, 0) => 255
(0, 1) => 40
(1, 1) => 170
(2, 1) => 255
(0, 2) => 80
(1, 2) => 210
(2, 2) => 255
```