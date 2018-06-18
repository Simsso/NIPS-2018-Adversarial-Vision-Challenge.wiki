## Linear Combinations
Linear combinations of inputs (for evaluation). Determine the distance from an image (when linearly approaching an image of another class) of the first miss-classified input. Analyze how noisy the classifications along the line are.

## Gradient Masking
Derivative penalties regularize training with penalities for high first and second order derivatives wrt input changes.

## Growing CNNs
Growing filters of the CNN, similiar to progressive growing of GANs. I have not seen any research that goes into this direction, but it might work. New filters would be faded in slowly.

## Fisher
Fisher information matrix for network size reduction Overcoming catastrophic forgetting in neural networks. The matrix contains information on how relevant certain weights are for classification.

## Dropout, Weight Decay, ...
Dropout on kernel level / additive noise to kernels of higher layers. This might be common already, we have to do research on that.

## Activations
Consider plotting a histogram of activations and getting a sense for how they behave differently when feeding adversarial examples. Clipping, leaky ReLu, ...

## Bounding-Boxes
Approaches similar to bounding-box training. Use only a portion of the image.

## Stacked HGDs
After training a HGD, train another HGD and put it in front of the "HGD-CNN" stack.

## Adversarial Training
Absolutely needed, just as a basis to build on top of. [Video introduction by Goodfellow](https://www.youtube.com/watch?v=CIfsB_EYsVI)

## Preprocessing Based Methods
* Guided Denoiser [Last year's winner](https://arxiv.org/abs/1712.02976)
* [JPEG compression](https://arxiv.org/abs/1705.02900)
* Auto-encoder
* Median filter, averaging filter, gaussian (low-pass) filter