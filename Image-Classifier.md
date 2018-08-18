Overview about our approaches of tackling the image classification task on [Tiny ImageNet](https://tiny-imagenet.herokuapp.com/).

### Models
This table contains the test accuracy of _noteworthy_ training runs.

| Name | Test acc. [%] | Steps | Notes |
| --- | ---: | ---: | --- |
| [resnet003](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/commit/99f67e10a8b9b0f19f2451ffd0979939a01c49f7) | ~~57~~[1] | ? | Configuration from [here](https://gitlab.crowdai.org/adversarial-vision-challenge/resnet18_model_baseline/blob/master/fmodel.py#L19) |
| [resnet_t01](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/commit/283390ad76b535b5454ec3e66a21314981cfc1f7) | 49.11 | 131.3k | ResNet baseline (re-written code) |

[1] Measurement was only taken on parts of the validation dataset (1k batch)