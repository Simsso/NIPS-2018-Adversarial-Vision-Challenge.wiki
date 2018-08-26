Overview about our approaches of tackling the image classification task on [Tiny ImageNet](https://tiny-imagenet.herokuapp.com/).

### Models
This table contains the test accuracy of _noteworthy_ training runs.

| Name | Test acc. [%] | Steps | Notes |
| --- | ---: | ---: | --- |
| [resnet003](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/commit/99f67e10a8b9b0f19f2451ffd0979939a01c49f7) | ~~57~~[1] | ? | Configuration from [here](https://gitlab.crowdai.org/adversarial-vision-challenge/resnet18_model_baseline/blob/master/fmodel.py#L19) |
| [resnet_t01](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/commit/283390ad76b535b5454ec3e66a21314981cfc1f7) | 49.11 | 131.3k | ResNet baseline (re-written code) |
| [resnet_t34a_adam](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/commit/b3ebd4ef3a6156fc717d061c3c16046e599beb14) | 53.53 | 48.4k | Deeper ResNet with Adam optimizer |


[1] Measurement was only taken on parts of the validation dataset (1k batch)

### Related Work
* [Stanford student paper](http://cs231n.stanford.edu/reports/2017/pdfs/928.pdf) (pre-trained Inception v3 on Tiny ImageNet)