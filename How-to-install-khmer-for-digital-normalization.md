### Installing ![Khmer](https://github.com/dib-lab/khmer) in a virtual environment
**Background Info**  Our campus servers only have python 2.6 installed and we as users don't have sudo access.  We need to build a local install of python 2.7.9 (or better) and then create a virtual environment to install our software into.  Once the virtual environment is built we can install khmer.

####Install a local python 2.7
1. wget https://www.python.org/ftp/python/2.7.9/Python-2.7.9.tgz
2. tar -xavf Python-2.7.9.tgz
3. cd Python-2.7.9
4. make clean
5. ./configure --prefix={path to your local python install destination}
6. make
7. make install


####Install virtualenv into our new local python install
1. wget https://pypi.python.org/packages/source/v/virtualenv/virtualenv13.0.3.tar.gz#md5=cd2043ea72448d65dcc54d33744c2214
2. tar -zxvf virtualenv-13.0.3.tar.gz
3. cd virtualenv-13.0.3
4. ../python2.7/bin/python2.7 setup.py build
5. ../python2.7/bin/python2.7 setup.py install

####Create the virtual environment
1. ../python2.7/bin/virtualenv ../python_2.7_virtual_env --python=../python2.7/bin/python2.7

####Attach to the virtual environment
1. source ../python_2.7_virtual_env/bin/activate

####Install 'nose' (required by screed)
pip install nose

####Install 'screed'
pip install screed

####Install 'khmer'
pip install khmer