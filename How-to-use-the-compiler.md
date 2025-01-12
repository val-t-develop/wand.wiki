# Use compiler in _res_ directory (usually used for testing the compiler)
You can create new directories in _res_ directory and write code there. To compile this code you may use 
```
make run
```
Output executable is _res/exe_.
# Use compiler in any directory
You can create directory in any place on your computer and write code there. To compile this code you should use compiler by writing full path to it. If you have copied compiler to _/bin_ or _/usr/bin_ directories you can use it by executing it in terminal like this:
```
wand ...
```
Here ... are your compilation arguments.
# Standard library
If you use compiler in _res_ directory you do not need do anything. If you use compiler in any directory WAND compiler will use standard library form _/usr/include/wand_.