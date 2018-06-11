# Google Cloud Platform: Products and Capability Analysis
## Intro
This section analyses the products and overall capabilities of Google Cloud Platform. It will cover all products, but delve into products, which could be more interesting for our specific use case. A profound objective analysis of GCP is required, due to the fact that a decision regarding choosing the deployment infrastructure has to be made soon, which will ultimately affect the future research.

## Our Use-Case
_Attention: These requirements are general and not final!_

The goal is to create and deliver a CNN-model, which is immune against adversarial examples generated using the delivered model and different attack methods. The process of creation of such a CNN-models includes beside programming the actual model using Python/Tensorflow, the training, testing and generating of scores.

### Training
Every given model has to be trained against the given dataset. Due to the fact there is currently no planning in using different datasets for different models, a single storage of all training jobs is sufficient. This single storage should have a reliable and fast connection to all training process and no problems with concurrent reads.
The training represents the most time and computation consuming phase. As we expect fast response in generating final scores to leverage our capability to test new ideas instantly, each training process should be optimised in model and use GPUs to help achieve our expectations.
As we plan to train large number of models with different parameters, cost-functions and ideas, a streamlined parallelizable training process and monitoring of the training, testing and evaluation (generating scores) is urgently needed.

### Testing
Once a model was trained successfully is has to be tested and validated against a subset of samples from the given dataset. This process has the same process requirements as the training process. It should start right after the training process. Afterwards the model should be saved into a central storage.

### Evaluation
The evaluation of the model should start right after the validation. As the model is attacked using the top-five attacks submitted by others in the competition, it is necessary to integrate these attacks into the evaluation process. The evaluation process should be implemented for each attack as already discussed in the [1. Working Group Meeting](https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/issues/1). The results (generated scores) and any further information about each attack should be stored in a central storage for future analysis. As the top-five attacks are chosen bi-weekly by the jury and the calculation of the score for each attack is the same process, it is necessary to be able to inject attacks dynamically and run attacks on our chosen models again.

### General
All kind of information about the infrastructure (such as resource consumption), deployments, training, testing and evaluation should be saved. 

## Google Cloud Platform Products

### Compute Engine
<img src="https://upload.wikimedia.org/wikipedia/en/1/18/Google_Compute_Engine_logo.png" width="100">

* create VM instances of public or private images 
* Docker Containers can be deployed and are launched automatically on available instances


