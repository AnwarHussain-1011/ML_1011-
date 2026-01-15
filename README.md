Machine Learning Notebooks, 3rd edition
=================================

This project aims at teaching you the fundamentals of Machine Learning in
python. It contains the example code and solutions to the exercises in the third edition of the O'Reilly book [Hands-on Machine Learning with Scikit-Learn, Keras and TensorFlow (3rd edition)](https://homl.info/er3):

<a href="https://homl.info/er3"><img src="https://learning.oreilly.com/library/cover/9781098125967/300w/" title="book" width="150" border="0" /></a>

**Note**: This is a fork of the original [ageron/handson-ml3](https://github.com/ageron/handson-ml3) repository.

## Quick Start

### Want to play with these notebooks online without having to install anything?

* <a href="https://colab.research.google.com/github/AnwarHussain-1011/ML_1011-/blob/main/" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> (recommended)

⚠ _Colab provides a temporary environment: anything you do will be deleted after a while, so make sure you download any data you care about._

<details>

Other services may work as well, but I have not fully tested them:

* <a href="https://mybinder.org/v2/gh/AnwarHussain-1011/ML_1011-/HEAD?filepath=%2Findex.ipynb"><img src="https://mybinder.org/badge_logo.svg" alt="Launch binder" /></a>

</details>

### Just want to quickly look at some notebooks, without executing any code?

* <a href="https://nbviewer.jupyter.org/github/AnwarHussain-1011/ML_1011-/blob/main/index.ipynb"><img src="https://raw.githubusercontent.com/jupyter/design/master/logos/Badges/nbviewer_badge.svg" alt="Render nbviewer" /></a>

* [github.com's notebook viewer](https://github.com/AnwarHussain-1011/ML_1011-/blob/main/index.ipynb) also works but it's not ideal: it's slower, the math equations are not always displayed correctly, and large notebooks often fail to open.

### Want to run this project using a Docker image?
Read the [Docker instructions](docker/README.md).

### Want to install this project on your own machine?

Start by installing [Anaconda](https://www.anaconda.com/products/distribution) (or [Miniconda](https://docs.conda.io/en/latest/miniconda.html)), [git](https://git-scm.com/downloads), and if you have a TensorFlow-compatible GPU, install the [GPU driver](https://www.nvidia.com/Download/index.aspx), as well as the appropriate version of CUDA and cuDNN (see TensorFlow's documentation for more details).

Next, clone this project by opening a terminal and typing the following commands:

    $ git clone https://github.com/AnwarHussain-1011/ML_1011-.git
    $ cd ML_1011-

Next, run the following commands:

    $ conda env create -f environment.yml
    $ conda activate homl3
    $ python -m ipykernel install --user --name=python3

Finally, start Jupyter:

    $ jupyter notebook

If you need further instructions, read the [detailed installation instructions](INSTALL.md).

# FAQ

**Which Python version should I use?**

I recommend Python 3.10. If you follow the installation instructions above, that's the version you will get. Any version ≥3.7 should work as well.

**I'm getting an error when I call `load_housing_data()`**

If you're getting an HTTP error, make sure you're running the exact same code as in the notebook. If the problem persists, please check your network configuration. 

**I'm getting an SSL error on MacOSX**

You probably need to install the SSL certificates. If you downloaded Python from the official website, run `/Applications/Python\ 3.10/Install\ Certificates.command` in a terminal.

**How do I update this project/libraries to the latest version?**

See [INSTALL.md](INSTALL.md)

## Credits
This project is based on the work by [Aurélien Géron](https://github.com/ageron) and the contributors of the [handson-ml3](https://github.com/ageron/handson-ml3) repository.
