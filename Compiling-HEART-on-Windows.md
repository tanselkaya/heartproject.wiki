This guide might include redundant steps, compiling the source code on Windows is not a straightforward process and might depend on your system configuration. This is what has worked for me. Please feel free to contribute to this page and add/remove steps & clarifications.

1. Download the source code from this repository. You can either install Git and make a clone, or download the source code as a .zip file.

2. Install msys2, update packages to the latest versions. 

* If you would like to use git, install git with
* pacman -S git
* If you need to build other x86 applications, install:
* pacman -S mingw-w64-i686-qt5
* If you need to build other x64 application, install:
* pacman -S mingw-w64-x86_64-qt5
* Clone git repository:
* git clone https://github.com/tanselkaya/heartproject

