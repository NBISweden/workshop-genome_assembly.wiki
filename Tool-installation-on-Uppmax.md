# Installing your own software on Uppmax

Uppmax provides many preinstalled tools for use by users. A list can be found at [Uppmax Software List](https://www.uppmax.uu.se/resources/software/installed-software/), with instructions how to load
them. 

However, sometimes what you want is not installed, or has conflicts with existing packages. In that case
it is best to make an environment (or set of environments) in which to install and run these tools.

## Installing tools via Conda

Conda is a package manager that allows installation of many tools, packages, and libraries. In particular, [Bioconda](https://bioconda.github.io/) provides many popular packages provided by the bioinformatic community (See [available packages](https://anaconda.org/bioconda/repo)). The advantage of using
this tool is that installation is reduced to a single command, and it takes care of installing dependencies too. Another useful feature is that these tools can be installed into multiple environments, meaning tools that would normally have dependency conflicts can use be installed and used separately by just activating and deactivating their environments.

### Installing Conda on Rackham

This section only describes how to install Conda for you. See below for installing tools using Conda.

As the Rackham cluster has access to the internet, it is fairly easy to install. Check the instructions
at [Bioconda](https://bioconda.github.io/user/install.html#install-conda) to ensure that the instructions 
below are up to date.

First, log in to Rackham and choose a directory where you want to install conda. 
This should be a folder on your project space, e.g.
`/proj/snic2019ABC/nobackup/miniconda3` (Do not create the `miniconda3` directory, but the rest should already exist). 
Copy this directory path into memory (or be prepared to type it out).

Second, get Miniconda and run the installer:
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
sh Miniconda3-latest-Linux-x86_64.sh
```

The installer will ask you to accept a license, and then ask you where you want to install conda. Paste the path
into the prompt, or write it out. It should be in your project space, preferably not backed up as it is easy to restore.
The installation path should look something like `/proj/snic2019ABC/nobackup/miniconda3`.

Once the installer is complete, it will ask you to restart your terminal. A more flexible option is to remember that
the following command will make conda available to you (and your other project members):

```bash
source /proj/snic2019ABC/nobackup/miniconda3/etc/profile.d/conda.sh
```

You should now have access to the conda package. Check using:

```bash
conda --help
```

Next setup where to look for software:
```bash
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```

Finally clean up installation by doing:
```bash
conda clean --all
```

Rackham has a hard limit on inode creation and conda will often be the culprit to why you cannot write to disk anymore if you have space left.

### Installation Conda on Bianca

This section only describes how to install Conda for you. See below for installing tools using Conda.

Bianca is a secure server, that prevents access to the internet. Getting tools and data onto Bianca is often 
considered troublesome, but here is a relatively simple solution that utilizes Uppmax's Transit server which
allows you to mount the wharf area of your Bianca project. Check the instructions
at [Bioconda](https://bioconda.github.io/user/install.html#install-conda) to ensure that the instructions 
below are up to date.

First, log in to the Transit server (`ssh user@transit.uppmax.uu.se`). There, mount your Bianca project wharf area
using:
```bash
mount_wharf sens1234
```

Second, get Miniconda and run the installer:

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
sh Miniconda3-latest-Linux-x86_64.sh
```

The installer will ask you to accept a license, and then ask you where you want to install conda. Install
miniconda into a `miniconda3` directory directly on the wharf area.
The installation path should look something like `/home/user/sens1234/miniconda3`. This is an absolute path
that will be hard coded into all of the conda scripts.

Next, `source` the conda environment to make `conda` available to you:
```bash
source /home/user/sens1234/miniconda3/etc/profile.d/conda.sh
```

Next setup where to look for software:
```bash
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```

Then install tools and environments as needed, described in a section below. Finally
clean up all the installation using:

```bash
conda clean --all
```

Next, exit from the Transit server, and log into Bianca. In your home directory, create a symlink to
the wharf area, which allows the hardcoded paths created in the conda installation to be valid again on Bianca.

```bash
ln -s /proj/sens1234/nobackup/wharf/user-sens1234/ sens1234
```

Check it all worked by `source`ing the conda environment and calling `conda`:
```bash
source /home/user/sens1234/miniconda3/etc/profile.d/conda.sh
conda --help
```

You should now be able to use conda packages and environments as normal.

### Installing tools with Conda

Follow the instructions at [Bioconda - Installing packages](https://bioconda.github.io/user/install.html#install-packages).

Note: Installing tools for use on Bianca, must be performed on the Transit server.

Installation is often as simple as:

```bash
conda install bwa
```

A new environment with multiple tools can be created like so:

```bash
conda create -n aligners bwa bowtie hisat star
```

Once you've made your installation, it's often a good idea to clean up with:
```bash
conda clean --all
```