On Windows, when cloning into a folder which directory is too deep, this will result in an error. The fix is to run the following command to change global git configurations.

`git config --global core.longpaths true`