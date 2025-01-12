# Dependencies
WAND compiler depends on llvm infrastructure so to build WAND compiler you must install llvm on your computer. WAND need _llvm-18.0.0_ or higher.
Also you need to install _make_, _meson_, and a _c++ compiler_ (_clang_ or _gcc_ are recomended).
### _Linux_ is supported officialy. _MacOS_ should work fine. _Windows_ is not supported yet.
# Installing
## Using installation scripts
To build and install compiler to _/bin_ you should execute _install.sh_ script with root permissions. You can do it by executing
```
sudo sh install.sh
```
It will build compiler and copy it to _/bin_ directory.
## Building from source code

To build WAND compiler you should download source code:
```
git clone https://github.com/val-t-develop/wand
```
or 
```
git clone https://gitlab.com/val.t.develop/wand
```
Then go to downloaded directory:
```
cd wand
```
Then setup your build. You should choose the compiler:
```
make setup_clang // for clang++
make setup_gcc   // for g++
make setup       // use default system compiler
```
If there are not any errors, you could build project using:
```
make build
```
The result program is _builddid/wand_.
Optionaly you can copy executable file anywhere. For example you can copy executable to _/usr/bin/_ or _/bin/_:
```
cp ./builddir/wand /usr/bin/wand // to copy to /usr/bin/
cp ./builddir/wand /bin/wand     // to copy to /bin/
```
Optionaly you can copy standard library to _/usr/incude/wand/wand_ or specify path to it all the times you are compiling. For example:
```
mkdir /usr/include/wand
cp -r res/wand /usr/include/wand/wand
```