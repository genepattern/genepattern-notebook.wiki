# Introduction:

Due to the complexity of the GPNB image, getting a development environment setup can be a bit of a chore (and on my mac impossible it seems) however as with so many other configuration issues of the past, Docker has come to the rescue once again.

The whole idea is that the current container from the GenePattern Notebook server already has everything installed and configured, so all we need to do is to run that container with our local git copies of the extensions mounted into the expected directories of the container.

So for example, to be able to work on the nbtools package (also from the GenePattern team and a dependency of this repository) we can do the following docker run to have the extension work out of our local nbtools copy in place if the once installed in the container.  So for example you could do this to run out of the local directory in which you have nbtools;

     `docker run --name gpnbdev -p 8888:8888 -v $PWD/nbtools/nbtools/static:/opt/conda/share/jupyter/nbextensions/nbtools -v $PWD:$PWD -w $PWD -it genepattern/genepattern-notebook:latest`

# Setting up a development environment

1. On your PC, install Docker
2. In some convenient directory, git clone this repository (and nbtools if desired and so on for other extensions)
3. `docker run --name gpnbdev -p 8888:8888 -v $PWD/genepattern-notebook/extension/genepattern/static:/opt/conda/share/jupyter/nbextensions/genepattern -v $PWD:$PWD -w $PWD -it genepattern/genepattern-notebook:latest`