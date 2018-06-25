This wiki page lists methods and ideas that can be used to score models with respect to their robustness against adversarial attacks.


## Activations
Plotting a histogram of activations and getting a sense for how they behave differently when feeding adversarial examples vs. normal samples.


## Plotting FGSM vs. Orthogonal Vector
Plotting the classification in two dimensions, where the first is given by the [FGSM attack](Adversarial-Attacks#fast-gradient-sign-method-fgsm) and the second is orthogonal. A plot of that kind can be seen in the image below. The validation is being done based on what these individual plots look like. Ideally, after some regularization, there would not be these two, distinct halves anymore.  
![screen shot 2018-06-21 at 13 50 18](https://user-images.githubusercontent.com/6556307/41717443-136c130e-755a-11e8-9bce-d33524f7de45.png)


## Layerwise Perturbation Graph
The layerwise perturbation graph is an idea taken from [last year's winning defense paper](https://arxiv.org/pdf/1712.02976.pdf) ([GoogleBrain is also using it](https://ai.googleblog.com/2018/06/how-can-neural-network-similarity-help.html)). For two inputs _x_ (normal image) and _x*_ (adversarial attack, generated from _x_), the graph plots the difference of activation outputs for every layer.

The "activation difference" for layer _l_ is defined as  
![E_l(x,x^*)=\frac{\lVert f_l(x)-f_l(x^*)\rVert}{\lVert f_l(x)\rVert}](https://timodenk.com/api/tex2img/E_l(x%2Cx%5E*)%3D%5Cfrac%7B%5ClVert%20f_l(x)-f_l(x%5E*)%5CrVert%7D%7B%5ClVert%20f_l(x)%5CrVert%7D?format=svg)

This is a plot from the source:  
![image](https://user-images.githubusercontent.com/6556307/41558121-2201bfc0-7340-11e8-8cb4-a8d9aca9b636.png)

Our fist experiments on the topic are being tracked in [#14](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/issues/14)


## Influence Functions
Paper [Understanding Black-box Predictions via Influence Functions](https://arxiv.org/abs/1703.04730). Using influence functions, the authors "trace a model's prediction through the learning algorithm and back to its training data, thereby identifying training points most responsible for a given prediction."


## Linear Combinations
Feed linear combinations of two inputs and check whether the classification around the samples is correct. Determine the distance from an image (when linearly approaching an image of another class) of the first miss-classified input. Analyze how noisy the classifications along the line are.  
![image](https://user-images.githubusercontent.com/6556307/41473623-20b06d2a-70ba-11e8-9dd3-b75b50a7f54b.png)
This figure plots classification over linear combination between a "1" and a "0" sample from the training data. Our first experiments can be found [here](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/issues/4).

Goodfellow is presenting a similar thing [here](https://youtu.be/CIfsB_EYsVI?t=19m50s) and shows that the classification will work just fine in most directions except for a few. Therefore, the linear combination method might not be efficient in terms of spotting vulnerabilities of a model.