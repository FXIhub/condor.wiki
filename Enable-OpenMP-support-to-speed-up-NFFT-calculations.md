## Installation on MacOS Sierra 10.12.6

### 1) Install clang with openmp

`brew install llvm`

### 2) Install fftw with openmp support

`brew install fftw --with-openmp`

### 3) Install nfft with openmp support

LLVM installs by default to `/usr/local/opt/llvm`. Set up a couple of environment variables for the installation with clang from LLVM:

```
export PATH="/usr/local/opt/llvm/bin":$PATH
export C_INCLUDE_PATH="/usr/local/opt/llvm/include":$C_INCLUDE_PATH
export CPLUS_INCLUDE_PATH="/usr/local/opt/llvm/include":$CPLUS_INCLUDE_PATH
export LIBRARY_PATH="/usr/local/opt/llvm/lib":$LIBRARY_PATH
export LD_LIBRARY_PATH="/usr/local/opt/llvm/lib":$LD_LIBRARY_PATH
export CC="/usr/local/opt/llvm/bin/clang"
```

Then download, configure, compile, and install the NFFT library:

```
wget https://www-user.tu-chemnitz.de/~potts/nfft/download/nfft-3.3.2.tar.gz
tar xvzf nfft-3.3.2.tar.gz
cd nfft-3.3.2
./configure --enable-openmp
make
make install
cd ..
```

### 4) Install Condor with openmp

Navigate to the Condor directory and remove any old installation if existing:

`python ./uninstall.py`

Then install Condor with threads enabled:

`python setup.py install --user --enable-threads=1`

### 5) Test your installation

```
cd examples/scripts/custom_map
python example.py`
```

You should get an output similar to this one:

```
nthreads = 8 (OMP_NUM_THREADS=(null))
nthreads = 8 (OMP_NUM_THREADS=(null))
```