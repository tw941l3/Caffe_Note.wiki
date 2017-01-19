# **Install Caffe Ubuntu 14.04**
***
### **安裝 CUDA Toolkit**
下載 [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit)
* `sudo dpkg -i "filename"`
* `sudo apt-get update`
* `sudo apt-get install cuda`
* `sudo reboot`

### **安裝 cuDNN**
下載 [cuDNN](https://developer.nvidia.com/cudnn)
* `tar -xzvf "filename"`
* `sudo cp cuda/lib64/lib* /usr/local/cuda/lib64/`
* `sudo cp cuda/include/cudnn.h /usr/local/cuda/include/`
* `sudo cp cuda/lib64/lib* /usr/local/cuda-8.0/lib64/`
* `sudo cp cuda/include/cudnn.h /usr/local/cuda-8.0/include/`
* `echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc`
* `echo 'export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc`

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

 `# WITH_PYTHON_LAYER := 1` > > >   `WITH_PYTHON_LAYER := 1`

 使用 CPU

 `# CPU_ONLY := 1` > > >  `CPU_ONLY := 1`

 使用 GPU

 `CPU_ONLY := 1` > > >  `USE_CUDNN := 1`

 `CUDA_DIR := /usr/local/cuda` > > >  `CUDA_DIR := /usr/local/cuda-8.0`

### **編譯 Caffe**
* `make all -j $(($(nproc) + 1))`
* `make test -j $(($(nproc) + 1))`
* `make runtest -j $(($(nproc) + 1))`
* `make pycaffe -j $(($(nproc) + 1))`
* `make distribute -j $(($(nproc) + 1))`

### **新增 Python 環境變數**
* `echo 'export PYTHONPATH=/xxx/xxx/caffe/python:$PYTHONPATH' >> ~/.bashrc`

### **重新啟動終端機**
* `python`
* > > > `import caffe`
