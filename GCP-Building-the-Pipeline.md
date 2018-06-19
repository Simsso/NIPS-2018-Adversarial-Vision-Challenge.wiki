#### Setup Build Triggers
Let's setup up our build triggers for automatically building Docker images and providing them in GCR.

1. Go to Google Container Registry (_GCR_)
1. Switch to Build Triggers
1. Create a trigger
1. Choose GitHub from the list
1. Authenticate on Github and grant access for GCP accessing your repositories
1. Choose the repository, you want build image for.
1. Let Google mirror your to [Google Source](https://source.developers.google.com/)
1. Setup your trigger as following image shows:

<img src="https://github.com/Simsso/NIPS-2018-Adversarial-Vision-Challenge/blob/deployment-pipeline-discussions/deployment/GCP-Build-Trigger.png" width="500">

This will listen for all new incoming tags in the given repository and trigger the build using the `deployment.json`-buildconfig file.

### Problems during Build Trigger Setup
* mirroring of repository fails

_Solution:_ Retried many times.

