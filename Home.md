# **Install Caffe Ubuntu 14.04 in Oracle VM VirtualBox**
***

### **安裝環境**
*  `sudo apt-get install -y build-essential`
* `sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev protobuf-compiler gfortran libjpeg62 libfreeimage-dev libatlas-base-dev git python-dev python-pip libgoogle-glog-dev libbz2-dev libxml2-dev libxslt-dev libffi-dev libssl-dev libgflags-dev liblmdb-dev python-yaml`
* `sudo easy_install pillow`
* `sudo apt-get install git`

### **下載 Caffe**
* `git clone https://github.com/tzutalin/caffe_test.git`

### **安裝 Python 環境**
* `cd caffe/`
* `cat python/requirements.txt | xargs -L 1 sudo pip install`
* `sudo ln -s /usr/include/python2.7/ /usr/local/include/python2.7`
* `sudo ln -s /usr/local/lib/python2.7/dist-packages/numpy/core/include/numpy/ /usr/local/include/python2.7/numpy`

### **修改 Caffe Makefile.config**
* `cp Makefile.config.example Makefile.config`
* `gedit Makefile.config`

 `PYTHON_INCLUDE := /usr/include/python2.7 \
		/usr/lib/python2.7/dist-packages/numpy/core/include`

 修改為

  `PYTHON_INCLUDE := /usr/include/python2.7 \
		/usr/local/lib/python2.7/dist-packages/numpy/core/include`

### **編譯 Caffe**
* `make all -j $(($(nproc) + 1))`
* `make test -j $(($(nproc) + 1))`
* `make runtest -j $(($(nproc) + 1))`
* `make pycaffe -j $(($(nproc) + 1))`
* `make distribute -j $(($(nproc) + 1))`

### **新增環境變數**
* `echo 'export PYTHONPATH=/xxx/xxx/caffe/python:$PYTHONPATH' >> ~/.bashrc`

### **重新啟動終端機**
* `python`
* > > > `import caffe`
