# Project Setup

![UHN](/resources/eigth-logo.pan-ouranos.jpg)

Setup the environment to run navigator.

## Install Miniconda

mkdir ~/miniconda3 \
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh \
cd ~/miniconda3 \
bash ./miniconda.sh -b -u -p ~/miniconda3 \
bin/conda init --all \
conda create -n jupyter_env python=3.12 \
conda activate jupyter_env \
conda install jupyter \
conda install numpy \
conda install scipy \
conda install matplotlib

