Currently DeamerProject exists of 2 public projects: [Deamer](https://github.com/Deruago/theDeamerProject) and [DLDL](https://github.com/Deruago/DLDL). In this page there will be information about how to install these two projects.

When you install other projects related to Deamer, it is recommended to first install "Deamer (compiler generator)", as most other projects rely upon it.

DeamerProject isn't primarily developed for Windows systems, so this documentation will only target linux devices. If you do want to install this on a Windows device, look at WSL and try doing this tutorial in WSL.

## Prerequisites
DeamerProject uses cmake for building its source code, building and running the tests, and install the project.
It is thus required to install cmake on your device, information about installing cmake can be found [here](https://cmake.org/install/).

If you want to generate compilers, it is recommended to also install the target generators, e.g. if you want to generate a compiler using flex and bison, then you are required to have flex and bison installed.

### Installing flex and bison
By default Deamer will generate flex lexers and bison++ parsers. So it is recommended that you install those too:
```bash
sudo apt install flex
sudo apt install bison++
```

## Install Deamer (compiler generator) 
1. ```bash
   git clone --recursive https://github.com/Deruago/theDeamerProject.git
   cd ./theDeamerProject/Deamer
   ```
2. ```bash
   mkdir build
   cd ./build
   cmake ..
   sudo cmake --build . --target install
   ```

## Install DLDL (LD Lang)
1. ```bash
   mkdir DLDL
   cd ./DLDL
   ```
2. ```bash
   git clone https://github.com/Deruago/DLDL.git
   cd ./DLDL
   ```
### Compile the executable

3. ```bash
   sudo make install
   ```
### Compile the executable and put it in the "bin/" directory

3. ```bash
   sudo make install_and_put_in_bin_dir # puts executable at: "/bin/DLDL"
   ```