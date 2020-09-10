[Wiki under construction: to be updated & improved]

The  current available training and OCR methodologies are listed below:

* Pixel Averaging

More machine learning methodologies and processes will be added in the future.

# Pixel Averaging

Pixel averaging is a simple method. It looks at the training data provided for each character and records how often pixels in the image are black (text) or white (background), this information is stored with the created model. As images are reduced to black and white, colour information is not required so images are reduced to a 2D matrix storing only 1 or 0 for pixel values in their respective locations.

### Training

In **image 1** it is highlighted for character B different values can be seen for pixels, depending on how often they contained information. These values are stored in the model as negatives. Pixels which never contained images are set to a user defined **negative value**, in **image 1** this is set to -1.

![](https://github.com/jnoxro/joker/blob/master/joker/Docs/joker-pixelaverage.png)
**[image 1] Pixel Averaging Overview**

### OCR

When an image is loaded to have OCR carried out, white pixels are set to 1, black pixels are set to -1. In **image 1** this is shown as image G/56.jpg is loaded as the OCR target.

To determine the character in the loaded image a scoring system is used; the [frobenius inner product](https://en.wikipedia.org/wiki/Frobenius_inner_product) is found between the OCR target and each character in the model. The highest scoring inner product is deemed to be from the closest matching model character.

[to be completed]