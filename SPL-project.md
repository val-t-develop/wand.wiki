# Packages
Every SPL project consists of packages. Package is a directory Where files are stored. Every file of package should start with package command with specified package name splited with dots. Package command looks like this:
```
package name.of.package;
```
PACKAGE NAME IS THE NAME OF DIRECTORY WHERE FILE IS STORED, NOT A NAME OF FILE!
You should run compiler in directory that contains package directory.
# Imports
In any file you can add import command with name of package you want to import. Import command looks like this:
```
import name.of.package.you.want.to.import;
```
# Compiling project
To compile your project you should run SPL compiler by executing _spl_ command. You should give to compiler such arguments:
* Directory or directories where packages needed for your project are stored
* You can give to compiler _-o_ option and then specify where SPL compiler should put your executable
* You can give to compiler _show c_ or _show w_ options to see the license 
So your command should look like this:
```
spl path_to_directory_1 path_to_directory_2 ... -o output_file_path
```