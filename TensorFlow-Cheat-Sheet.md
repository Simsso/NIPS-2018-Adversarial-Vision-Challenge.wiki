## Setting Up Your Local Environment
It is assumed that you have Python (2 or 3) already installed. 

### Install virtualenv
```
pip install virtualenv
``` 

### Create a new virtual environment
```
cd ~
mkdir .env
virtualenv ~/.env/tf
``` 

### Activate the environment
Do this step each time you're starting to work on your project:
``` 
source ~/.env/tf/bin/activate
``` 
To leave the virtual environment, use `deactivate`.
You can also create an alias so you can simply type `tf` to activate the environment:
Append `alias tf="source ~/.env/tf/bin/activate"` to your `~/.bash_profile`.

### Install TensorFlow
```
pip install tensorflow
``` 

# TensorFlow Cookbook
TODO
