Currently DeamerProject exists of 2 public projects: [Deamer](https://github.com/Deruago/theDeamerProject) and [DLDL](https://github.com/Deruago/DLDL). In this page there will be information about how to install these two projects.

When you install other projects related to Deamer, it is recommended to first install "Deamer (compiler generator)", as most other projects rely upon it.

## Install Deamer (compiler generator) 
1. ```bash
   mkdir DeamerProject
   cd ./DeamerProject
   ```
2. ```bash
   git clone https://github.com/Deruago/theDeamerProject.git
   cd ./theDeamerProject
   ```
### Compile the library

3. ```bash
   cd ./Deamer
   sudo make install # This compiles the library, but does not put it in system header directory.
   ```
### Compile the library and put it in system dirs

3. ```bash
   cd ./Deamer
   sudo make install_into_system_dirs # headers goes to: "/usr/include/Deamer/", library goes to: "/usr/lib/Deamer/"
   ```
### Lexer/Parser generation
By default Deamer will generate flex lexers and bison++ parsers. So you should install those too:
```bash
sudo apt install flex
sudo apt install bison++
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