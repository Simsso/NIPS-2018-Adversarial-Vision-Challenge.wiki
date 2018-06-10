# Google Cloud Platform: Products and Capability Analysis
## Intro
This section analyses the products and overall capabilities of Google Cloud Platform. It will cover all products, but delve into products, which could be more interesting for our specific use case. A profound objective analysis of GCP is required, due to the fact that a decision regarding choosing the deployment infrastructure has to be made soon, which will ultimately affect the future research.

## Our Use-Case
_Attention: These requirements are general and not final!_

The goal is to create and deliver a CNN-model, which is immune against adversarial examples generated using the delivered model and different attack methods. The process of creation of such a CNN-models includes beside programming the actual model using Python/Tensorflow, the training, testing and generating of scores.

### Training
Every given model has to be trained against the given dataset. Due to the fact there is currently no planning in using different datasets for different models, a single storage of all training jobs is sufficient. This single storage should have a reliable and fast connection to all training process and no problems with concurrent reads.
The training represents the most time and computation consuming phase. As we expect fast response in generating final scores to leverage our capability to test new ideas instantly, each training process should be optimised in model and use GPUs to help achieve our expectations.
As we plan to train large number of models with different parameters, cost-functions and ideas, a streamlined training process and monitoring of the training process, testing and generated scores is urgently needed.






