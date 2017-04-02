To get started, let's use the following greyscale image as example:

```python
image = [
    [0.0, 0.5, 1.0],
    [0.1, 0.6, 1.0],
    [0.2, 0.7, 1.0]
]
```
In this image, the top left pixel is black, the center pixel is grey and the rightmost pixels are white. A neural network can learn to represent this image.

**Input**: (x, y) coordinates  
**Output**: Pixel brightness (value between 0 and 1)