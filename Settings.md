On Windows, when cloning into a folder which directory is too deep, this will result in an error. The fix is to run the following command to change global git configurations.

`git config --global core.longpaths true`
# When cloning into a new machine
* remember to add keys by ssh-keygen and heroku keys:add
* remember to npm install because node_modules are not tracked