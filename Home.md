# **Install Caffe Ubuntu 14.04 in Oracle VM VirtualBox**
***

### **安裝環境**
1. `sudo apt-get install -y build-essential`
2. `sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev protobuf-compiler gfortran libjpeg62 libfreeimage-dev libatlas-base-dev git python-dev python-pip libgoogle-glog-dev libbz2-dev libxml2-dev libxslt-dev libffi-dev libssl-dev libgflags-dev liblmdb-dev python-yaml`
3. `sudo easy_install pillow`
4. `sudo apt-get install git`

### ****************************************************下載Caffe****************************************************
### `git clone https://github.com/BVLC/caffe.git`
### `cd caffe/`
### `cat python/requirements.txt | xargs -L 1 sudo pip install`