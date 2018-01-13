This guide might include redundant steps. Compiling the source code on Windows is not a straightforward process and might depend on your system configuration. This is what has worked for me. Please feel free to contribute to this page and add/remove steps & clarifications.

1. Install Msys2 and update packages to the latest versions. 
* Download from http://www.msys2.org/
* Install Msys2 and run MSYS2 64 bit. It is recommended that you use a 64 bit Windows.
* Update using pacman -Syuu
* Exit the MSYS shell using Alt+F4, update again with pacman -Syuu
* Install git and make with
* pacman -S git mingw-w64-x86_64-toolchain make mingw-w64-x86_64-cmake
2. Use git to clone the git repository:
* git clone https://github.com/tanselkaya/heartproject

3. Download Visual Studio 2017 Community Edition from Microsoft. I made a full installation. This might be unnecessary.
 
* https://www.visualstudio.com/tr/downloads

4. Download and build Boost libraries. It is best that you build the library on your own computer. Most of the compilation problems I have experienced occured because of unmatching library versions. You might have Visual Studio 2017, the libraries might be for Visual Studio 2013. Similarly you might be on a 64 bit machine and the libraries you are trying to use are for 32 bit machines etc. 

* Download boost libraries from http://www.boost.org , I have downloaded boost_1_66_0.zip
* Unzip boost to C:\local\boost_1_66_0
* Visit the folder and execute bootstrap.bat from a command prompt
* Modify boostcpp.jam file and set build-type to complete at line 52
* Execute b2 from a command prompt
* Building all of the libraries will take some time and the resulting libraries will be placed in stage/lib
* In boost libraries, the letters mean the following 
* mt multithreading enabled
* s runtime-link static
* g runtime-debugging on
* d variant debug 

5. Set library pats and include directories. Make a .bat file using a text editor. Run this bat file in Admin mode.

* SETX BOOST_ROOT "C:\local\boost_1_66_0\" /M
* SETX BOOST_LIBRARYDIR "C:\local\boost_1_66_0\" /M
* SETX BOOST_LIB_PATH "C:\local\boost_1_66_0\stage\lib" /M
* SETX BOOST_INCLUDE_PATH "C:\local\boost_1_66_0\" /M
* SETX PATH "%PATH%;C:\Program Files (x86)\MSBuild\14.0\bin\amd64" /M

6. Run MSYS2 64bit MinGW and visit the repository folder that you have cloned using git. In my case it is in the home folder of my user PC. Run make to prepare the build files.

* cd C:\msys64\home\PC\heartproject
* make 

7. Open the resulting project files in the build/release folder. Double click the CryptoNote.sln file. This will run Visual Studio and open up all the project files.

* Build the ALL BUILD solution
* If you run into linking problems, open the Properties of each problematic build and add the library path to the linker folders at General as Additional Library Directories. The builder will tell you which library file is missing and you can search for it with Windows. If you can't bbuild the missing library files, you can download them from the boost.org website as binaries. 
* The built binaries can be found in the build\release\src\Debug folder







