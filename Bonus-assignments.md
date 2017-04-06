When you're done with the tutorial, it's really up to you what you want to do next. However, here are some suggestions:

* See what the neural output image looks like during training
* Try with bigger images, for example 64x64 or 128x128. For example, load PNG files from your file system.
* Try increasing the size of your neural network. Add more layers and add more hidden nodes in each layer.

The following python module implements the three suggestions above:
https://github.com/iver56/image-regression/blob/master/train.py

Here are some more suggestions, if you have time:

* Add support for color output. Basically, you can try to have 3 entries (RGB) in the output vector instead of just one (greyscale).
* Train the neural network on only a part of the image, and afterwards let it interpolate output values on areas where it hasn't been trained. One way to do this is loading a second image that is a "mask", an image with only black and white pixels, that indicates which of the pixels in the input image should be included in the training data.
* Encode several images in the same neural network. For starters, you could try to extend the input vector so it has 3 entries instead of 2. The third entry could be a boolean that tells the neural network which of two images it should output. Afterwards, when the neural network is trained, try to "fade" between the images by setting the third input entry to values between 0 and 1.
* Plot the loss curve. Try different optimizers and compare their convergence rate.