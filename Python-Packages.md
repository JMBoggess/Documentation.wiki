<sub>[Home](./)</sub>

# Deploying Packages to a SharePoint Directory

## Deployment Options
Python packages are typically distributed using conda-forge or pypy. These options, however, require the package be made public. Anaconda cloud allows private packages with an enterprise subscription (costing around $10,000 annually).

A working solution was found by using a shared folder (SharePoint) to act as a conda "channel".

# Setup the Channel
Open an Anaconda prompt and type:

`conda config --add channels PathToChannel`

PathToChannel is the full windows path to the new channel. You must have the SharePoint folder synced to your computer or a network folder mapped. Once it is synced, you can browse the SharePoint files using Windows file explorer. The folder containing the channel is titled "Conda". 

Note, you will only need to setup the channel once.

# Install the Package
Open an Anaconda prompt and ensure you are in the desired target environment. Switch environments by typing:

`conda activate env`

Where `env` is the name of the desired environment.

Once in the desired environment, type:

`conda install package-name`

In the future, you can update your installed package to the latest version using:

`conda update package-name`

To see what version you are running type:

`conda list package-name`
