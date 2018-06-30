Attacks can be transferred across models. That's a _requirement_ for black box attacks.

## Random Search
Random search around a sample. We have to get a sense for the likelihood of hitting an adversarial example with random search. If that's possible within a reasonable amount of time, it would help use to better validate the stability of a model because the gradient points only locally into the right direction but behind a hill on the other side there might be adversarial examples as well.

## Fast Gradient Sign Method (FGSM)
Finds an attack by computing the gradient of the loss with respect to the input. The input is altered according to this gradient. Introduced by [Goodfellow, Shlens, Szegedy (2014)](https://arxiv.org/pdf/1412.6572.pdf).

![\boldsymbol\eta=\epsilon\text{sign}(\nabla_\boldsymbol xJ(\boldsymbol\theta,\boldsymbol x, y))](https://timodenk.com/api/tex2img/%5Cboldsymbol%5Ceta%3D%5Cepsilon%5Ctext%7Bsign%7D(%5Cnabla_%5Cboldsymbol%20xJ(%5Cboldsymbol%5Ctheta%2C%5Cboldsymbol%20x%2C%20y))?format=svg)

![image](https://user-images.githubusercontent.com/6556307/41718032-fbbc0c76-755b-11e8-902e-f752438935d6.png) ![image](https://user-images.githubusercontent.com/6556307/41718050-0fe0cd68-755c-11e8-9e57-864f75e0daef.png)  
Input _x_ (left) and the gradient of the class "0" (right)

## Iterated FGSM
The iterated fast gradient sign method (I-FGSM) repeats the gradient computation several times. The image update rule is defined as:

![\boldsymbol{X}^{\text{adv}}_{N+1} = \text{Clip}_{X, \epsilon}\left\{ \boldsymbol{X}^{\text{adv}}_{N} + \alpha \text{sign} \left( \nabla_X J(\boldsymbol{X}^{\text{adv}}_{N}, y_{true})  \right) \right\}](https://timodenk.com/api/tex2img/%5Cboldsymbol%7BX%7D%5E%7B%5Ctext%7Badv%7D%7D_%7BN%2B1%7D%20%3D%20%5Ctext%7BClip%7D_%7BX%2C%20%5Cepsilon%7D%5Cleft%5C%7B%20%5Cboldsymbol%7BX%7D%5E%7B%5Ctext%7Badv%7D%7D_%7BN%7D%20%2B%20%5Calpha%20%5Ctext%7Bsign%7D%20%5Cleft(%20%5Cnabla_X%20J(%5Cboldsymbol%7BX%7D%5E%7B%5Ctext%7Badv%7D%7D_%7BN%7D%2C%20y_%7Btrue%7D)%20%20%5Cright)%20%5Cright%5C%7D?format=svg)  
where the base case is

![\boldsymbol{X}^{\text{adv}}_{0} = \boldsymbol{X}](https://timodenk.com/api/tex2img/%5Cboldsymbol%7BX%7D%5E%7B%5Ctext%7Badv%7D%7D_%7B0%7D%20%3D%20%5Cboldsymbol%7BX%7D?format=svg)

## Least Likely Class

> [FGSM and I-FGSM] are sufficient for application to datasets such as MNIST and CIFAR-10, where the number of classes is small and all classes are highly distinct from each other. On ImageNet, with a much larger number of classes and the varying degrees of significance in the difference between classes, these methods can result in uninteresting misclassifications.

This attack is targeted and aims to find an adversarial example that is classified as the least likely class for an image _x_.

The image update rule is very similar to I-FGSM (same base case), except the goal is to make the model predict the least likely (LL) class:

![y_{\text{target}} = \arg\min_{y} \left\{ p( y \mid \boldsymbol{X} ) \right\}](https://timodenk.com/api/tex2img/y_%7B%5Ctext%7Btarget%7D%7D%20%3D%20%5Carg%5Cmin_%7By%7D%20%5Cleft%5C%7B%20p(%20y%20%5Cmid%20%5Cboldsymbol%7BX%7D%20)%20%5Cright%5C%7D?format=svg)

![\boldsymbol{X}^{\text{adv}}_{N+1} = \text{Clip}_{X, \epsilon}\left\{ \boldsymbol{X}^{\text{adv}}_{N} - \alpha \text{sign} \left( \nabla_X J(\boldsymbol{X}^{\text{adv}}_{N}, y_{\text{target})  \right) \right\}](https://timodenk.com/api/tex2img/%5Cboldsymbol%7BX%7D%5E%7B%5Ctext%7Badv%7D%7D_%7BN%2B1%7D%20%3D%20%5Ctext%7BClip%7D_%7BX%2C%20%5Cepsilon%7D%5Cleft%5C%7B%20%5Cboldsymbol%7BX%7D%5E%7B%5Ctext%7Badv%7D%7D_%7BN%7D%20-%20%5Calpha%20%5Ctext%7Bsign%7D%20%5Cleft(%20%5Cnabla_X%20J(%5Cboldsymbol%7BX%7D%5E%7B%5Ctext%7Badv%7D%7D_%7BN%7D%2C%20y_%7BLL%7D)%20%20%5Cright)%20%5Cright%5C%7D?format=svg)

Compared to FGSM and I-FGSM, this method is more effective.

![image](https://user-images.githubusercontent.com/6556307/42122060-494322ae-7c3c-11e8-9f93-879384597b17.png)  
[Kurakin, Goodfellow, Bengio (2016)](https://arxiv.org/pdf/1607.02533.pdf)

## Adversarial Transformation Networks
### The Basic Idea
Instead of applying the gradient on the input from some network to the input image like FGSM does it, the approach of Adversarial Transformation Networks (ATNs) is to train a separate (convolutional) neural network which produces adversarial images as outputs. 

### Architecture and Setup
The loss function for the ATN is given by ... 

### Discussion
ATNs generate a very different type of adversarial examples than gradient-based techniques such as FGSM. 
As presented in the [paper](https://arxiv.org/abs/1703.09387), this implies that it is necessary to train one network for each adversarial target-class. 


---

## Weblinks
* https://github.com/bethgelab/foolbox
* https://github.com/tensorflow/cleverhans