# Google Cloud Platfrom: Products and Capability Analysis
## Intro
This section analyses the products and overall capabilities of Google Cloud Platform. It will cover all products, but delve into products, which could be more interesting for our specific use case. A profound objective analysis of GCP is required, due to the fact that a decision regarding choosing the deployment infrastructure has to be made soon, which will ultimately affect the future research.

## Our Use-Case
_Attention: These requirements are general and not final!_

The goal is to create and deliver a CNN-model, which is immune against adversarial examples generated using the delivered model and different attack methods. The process of creation of such a CNN-models includes beside programming the actual model using Python/Tensorflow, the training, testing and generating of scores.

### Training
Every given model has to be trained against the given dataset. Due to the fact there is currently no planning in using different datasets for different models, a single storage of all training jobs is sufficient. The only requirement is a fast connection to the actual training process.






