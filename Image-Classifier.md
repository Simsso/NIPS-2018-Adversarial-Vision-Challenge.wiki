Overview about our approaches of tackling the image classification task on [Tiny ImageNet](https://tiny-imagenet.herokuapp.com/).

## Models
This table contains the test accuracy of _noteworthy_ training runs.

| Name | Test acc. [%] | Steps | Notes |
| --- | ---: | ---: | --- |
| [resnet003](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/commit/99f67e10a8b9b0f19f2451ffd0979939a01c49f7) | ~~57~~[1] | ? | Configuration from [here](https://gitlab.crowdai.org/adversarial-vision-challenge/resnet18_model_baseline/blob/master/fmodel.py#L19) |
| [resnet_t01](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/commit/283390ad76b535b5454ec3e66a21314981cfc1f7) | 49.11 | 131.3k | ResNet baseline (re-written code) |
| [resnet_t34a_adam](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/commit/b3ebd4ef3a6156fc717d061c3c16046e599beb14) | 53.53 | 48.4k | Deeper ResNet with Adam optimizer |
| [resnet_crowdai_dr0.8](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/commit/318e472451228190683c90f166527796afcb90b3) | **55.81** | 60.92k | Aggressive dropout |

[1] Measurement was only taken on parts of the validation dataset (1k batch)

## Adversarial Logit Pairing
Code at [TF models GitHub repo](https://github.com/tensorflow/models/tree/master/research/adversarial_logit_pairing) contains checkpoints and training procedures for Tiny ImageNet classifiers. The paper can be found [here](https://arxiv.org/abs/1803.06373).

It seems to be a reasonable approach to load the model weights and fine-tune.

**Shell commands**  
The code is not Python 3.6 compatible; Python 2.7 works.  
Training from scratch
```shell
python train.py --model_name="resnet_v2_50" --hparams="train_adv_method=clean" --dataset="tiny_imagenet" --dataset_image_size=64 --output_dir="./tmp/adv_train" --tiny_imagenet_data_dir="tiny-imagenet-tfrecord"
```
Evaluation
```shell
python eval.py --train_dir=./tmp/adv_train --trainable_scopes="resnet_v2_50/logits,resnet_v2_50/postnorm" --dataset=tiny_imagenet --dataset_image_size=64 --adv_method=clean --hparams="eval_batch_size=50" --eval_once=True --tiny_imagenet_data_dir="tiny-imagenet-tfrecord"
```

## Related Work
* [Stanford student paper](http://cs231n.stanford.edu/reports/2017/pdfs/928.pdf) (pre-trained Inception v3 on Tiny ImageNet)