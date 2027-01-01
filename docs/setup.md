# Project Setup

![UHN](/resources/eigth-logo.pan-ouranos.jpg)

Setup the environment to run navigator.

## Install OpenGL

sudo apt install libgl1-mesa-dev libgl1-mesa-glx libegl1-mesa mesa-utils xvfb
sudo apt-get install libegl1 libgl1 libxkbcommon-x11-0 libxcb-cursor0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 libxcb-render-util0 libxcb-xinerama0 libxcb-xfixes0
sudo apt install x11-apps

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
conda install -c conda-forge pyside6 qt6-main
conda install -c conda-forge moderngl
