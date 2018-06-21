## Gradient Masking
Derivative penalties regularize training with penalties for high first (and second) order derivatives with respect to input changes. The term was introduced [here](https://arxiv.org/abs/1602.02697). The loss function is extended by a regularization term that penalizes high gradients:
![l(\theta)=\lVert f_\theta(x)-y_\text{target}\rVert+\left\lVert\frac{\partial f_\theta(x)}{\partial x}\right\rVert](https://timodenk.com/api/tex2img/l(%5Ctheta)%3D%5ClVert%20f_%5Ctheta(x)-y_%5Ctext%7Btarget%7D%5CrVert%2B%5Cleft%5ClVert%5Cfrac%7B%5Cpartial%20f_%5Ctheta(x)%7D%7B%5Cpartial%20x%7D%5Cright%5CrVert?format=png)

## Growing CNNs
While [growing GANs](https://arxiv.org/pdf/1710.10196.pdf) have proven effective, it might be possible to transfer this method to CNNs, by growing filters of the CNN. That way the learned filters might be very different from _normal_ approaches and black-box attacks with transferred examples might fail. I have not seen any research that goes into this direction, but it might be something interesting to try.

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

## Activation Anomaly Detection
Training a second network that takes the classifier's activations as an input and outputs whether the current sample is adversarial or not. Backpropagate the loss to play a min-max-game between classifier and adversarial-attack-detection network.

## CNN Filter Encoding
Feed the CNN filter outputs (multiple filters) into an auto-encoder and build following conv layers on top of the representation.
![screen shot 2018-06-20 at 23 48 26](https://user-images.githubusercontent.com/6556307/41686470-84f605fa-74e4-11e8-9a1c-642aad536ef0.png)
