# Use compiler in _res_ directory (usually used for testing the compiler)
You can create new directories in _res_ directory and write code there. To compile this code you may use 
```
make run
```
Output executable is _res/exe_.
# Use compiler in any directory
You can create directory in any place on your computer and write code there. To compile this code you should use compiler by writing full path to it. If you have copied compiler to _/bin_ or _/usr/bin_ directories you can use it by executing it in terminal like this:
```
spl ...
```
Here ... are your compilation arguments.
# Standard library
If you use compiler in _res_ directory you do not need do anything. If you use compiler in any directory you _must_ specify standard library path to compiler. There are few ways to do it.
* You may copy _res/spl_ directory to your working directory and set it as input file like this
```
spl your_working_directory/spl your_other_files ...
```
where ... are your compilation arguments.
* You may copy _res/spl_ directory to your working directory and set all your working directory as input file like this
```
spl your_working_directory ...
```
where ... are your compilation arguments.
* NOT_WORKING_NOW! You may specify other standard library path to compiler like this
```
spl path_to_standard_library your_working_directory ...
```
where ... are your compilation arguments.