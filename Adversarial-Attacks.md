Attacks can be transferred across models. That's a _requirement_ for black box attacks.

## Random Search
Random search around a sample. We have to get a sense for the likelihood of hitting an adversarial example with random search. If that's possible within a reasonable amount of time, it would help use to better validate the stability of a model because the gradient points only locally into the right direction but behind a hill on the other side there might be adversarial examples as well.

## Fast Gradient Sign Method (FGSM)
Finds an attack by computing the gradient of the loss with respect to the input. The input is altered according to this gradient. Introduced by [Goodfellow, Shlens, Szegedy (2014)](https://arxiv.org/pdf/1412.6572.pdf).  
![\boldsymbol\eta=\epsilon\text{sign}(\nabla_\boldsymbol xJ(\boldsymbol\theta,\boldsymbol x, y))](https://timodenk.com/api/tex2img/%5Cboldsymbol%5Ceta%3D%5Cepsilon%5Ctext%7Bsign%7D(%5Cnabla_%5Cboldsymbol%20xJ(%5Cboldsymbol%5Ctheta%2C%5Cboldsymbol%20x%2C%20y))?format=png)

![image](https://user-images.githubusercontent.com/6556307/41718032-fbbc0c76-755b-11e8-902e-f752438935d6.png) ![image](https://user-images.githubusercontent.com/6556307/41718050-0fe0cd68-755c-11e8-9e57-864f75e0daef.png)  
Input _x_ (left) and the gradient of the class "0" (right)

---

## Weblinks
* https://github.com/bethgelab/foolbox
* https://github.com/tensorflow/cleverhans