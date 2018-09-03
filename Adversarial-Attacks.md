Attacks can be transferred across models. That's a _requirement_ for black box attacks.

## Random Search
Random search around a sample. We have to get a sense for the likelihood of hitting an adversarial example with random search. If that's possible within a reasonable amount of time, it would help use to better validate the stability of a model because the gradient points only locally into the right direction but behind a hill on the other side there might be adversarial examples as well.

## L-BFGS
[Szegedy et al (2014)](https://arxiv.org/pdf/1312.6199.pdf)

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

## Projected Gradient Descent (PGD)
_not to be confused with PDG (paper discussion group)_

This defense has been proposed by Madry et al. (2017) in their paper [Towards Deep Learning Models Resistant to Adversarial Attacks](https://arxiv.org/abs/1706.06083). Explanation taken from [here](https://arxiv.org/abs/1803.06373):

Initializing the search for an adversarial example at a random point within the allowed norm ball, then running several iterations of Least Likely Class (Kurakin et al., 2017; described [above](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/wiki/Adversarial-Attacks/_edit#least-likely-class)) to find an adversarial example.

## JSMA
[Paper](https://arxiv.org/abs/1511.07528)
Train _n_ classifiers with the same architecture on the same data. Add the losses and perform gradient ascend on the loss wrt. the input. How long does it take on average to find an adversarial example.

## Adversarial Transformation Networks
[Paper](https://arxiv.org/abs/1703.09387)

### The Basic Idea
Instead of applying the gradient on the input from some network to the input image like FGSM does it, the approach of Adversarial Transformation Networks (ATNs) is to train a separate (convolutional) neural network which produces adversarial images as outputs.  Transformations made by the ATN are not general; they are tied to the network it is trained to attack.

### Architecture and Setup
An ATN is defined as a function

![ATN network](https://timodenk.com/api/tex2img/g_%7Bf%2C%20%5Ctheta%7D%3A%20%5Cmathbf%7BX%7D%20%20%5Crightarrow%20%5Cmathbf%7BX%7D%2C%20x%20%5Cmapsto%20x'?format=svg), where f is the target network and ![theta](https://timodenk.com/api/tex2img/%5Ctheta?format=svg) are the network parameters. The goal is that x is very similar to x', but the classification by f is different: 

![argmax_unequal](https://timodenk.com/api/tex2img/argmax%20f(x)%20%E2%89%A0%20argmax%20f(x')?format=svg)

### Loss
The loss function is given by

![ATN loss](https://timodenk.com/api/tex2img/%5Cbeta%20L_%7B%5Cmathbf%7BX%7D%7D(g_%7Bf%2C%20%5Ctheta%7D(x_i)%2C%20x_i)%20%2B%20%5Calpha%20L_%7B%5Cmathbf%7BY%7D%7D(f(g_%7Bf%2C%20%5Ctheta%7D(x_i))%2C%20f(x_i))?format=svg)

Here:
* L_x is the standard L2-loss between the adversarial and clean images.
* L_y is a bit more complex. Broadly speaking, it returns how well the probability distribution given by the target network f on the adversarial image matches an adversarial probability distribution (with the target class as highest probability and the other classes' order the same as on the clean image). The key idea is, not to use a one-hot encoding for the target probability distribution, but use the current _uncertainty_ of the model as a basis.
* Alpha and Beta are just hyperparameters that determine the emphasis of L_x vs. L_y.

### Discussion
ATNs generate a very different type of adversarial examples than gradient-based techniques such as FGSM. 
As presented in the paper, this implies that it is necessary to train one network for each adversarial target-class. 

> The transformations maintain the large, empty regions of the image. Unlike many previous studies in attacking classifiers, the addition of salt-and-pepper type noise did not appear

## Momentum Iterative Gradient-Based Methods (NIPS 2017 attack winner)
* [Paper](https://arxiv.org/abs/1710.06081)
* [Code](https://github.com/dongyp13/Non-Targeted-Adversarial-Attacks)

### The Basic Idea
Instead of making only one gradient-step (FGSM) or many iterative but independent small steps (iterative FGSM), the idea here is to accumulate a velocity vector in the gradient direction of the loss across iterations.

### Algorithm
In the paper, the following pseudo-code is given:

![MI-FGSM](https://user-images.githubusercontent.com/10894273/42461781-a02e1b52-83a1-11e8-8f3f-846f4fe37b54.png)

This satisfies the L-infinity norm constraint (with maximum perturbation epsilon). As one can see, one accumulates the gradients in each iteration in g_t, weighted by a decay factor µ.

### Discussion
The results in the paper suggest that the MI-FGSM method boosts the success rates of adversarial examples. 

The reason by which the authors try to explain this fact is that one-step based methods like FGSM assume a linear decision boundary in the input space. In practice though, this linearity assumption does not always hold, which limits the effectiveness of one-step approaches. While standard iterative methods of course solve this problem, they are - like neural network optimization in general - prone to being stuck at local maxima (of the loss function).

Here, the momemtum-based approach might save the day, because it stabilizes update directions and may escape local maxima. 

The authors further describe how they adapt their MI-FGSM attack for an ensemble of models. The gist is that they fuse the logit activation of the different models by a weighted sum. Details can be found in section 3.2 in the paper.

---

## Weblinks
* https://github.com/bethgelab/foolbox
* https://github.com/tensorflow/cleverhans