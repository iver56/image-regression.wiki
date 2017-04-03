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

**Input**: (x, y) coordinates
**Output**: Pixel brightness (value between 0 and 1)