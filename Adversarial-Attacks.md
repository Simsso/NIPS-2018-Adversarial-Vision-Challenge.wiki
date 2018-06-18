Attacks can be transferred across models. That's a _requirement_ for black box attacks.

## Random Search
Random search around a sample. We have to get a sense for the likelihood of hitting an adversarial example with random search. If that's possible within a reasonable amount of time, it would help use to better validate the stability of a model because the gradient points only locally into the right direction but behind a hill on the other side there might be adversarial examples as well.

## Linear Combinations

## Fast Gradient Sign Method (FGSM)
Target and un-targeted

## Adversarial Training
Absolutely needed, just as a basis to build on top of. [Video introduction by Goodfellow](https://www.youtube.com/watch?v=CIfsB_EYsVI)

## Preprocessing Based Methods
* Guided Denoiser [Last year's winner](https://arxiv.org/abs/1712.02976)
* [JPEG compression](https://arxiv.org/abs/1705.02900)
* Auto-encoder
* Median filter, averaging filter, gaussian (low-pass) filter