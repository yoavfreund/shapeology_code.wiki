## yaml files
shape_params.yaml should include only shape parameters.
Another one called path.yaml include two dictionaries one for aws and one for local.
## organization of the configuration
The configuration should be designed in such a way that anybody can use the software on any computer after setting a few environment variables.

Two directories with all of the configuration files.
* a directory is part of the github and includes anything that does not have credential
The path to this directory is relative to the environment variable, $SHAPOLOYGY_ROOT.
* a directoty contains all of the credential /deployment specific files.
$VAULT points to this directory.

## The directions for use should only refer to the master branch.

In other words, the kui_dev branch has to be merge with the master.

## confiure.sh => virtual_env.sh
## after clone, setting root directory
Set an EXPORT of root directory to the shapology code
## credentials on aws instances can be transferred using aws-jupyter
## Goals: 
1. Professor can be able to follow the directions.
2. Sid can use it for czi to tiff.