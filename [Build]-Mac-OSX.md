### How to build

So, for starters, assuming that your folder where all the three main repositories have been cloned into is **WORK_FOLDER**, then follow these steps : 

```
$ cd $WORK_FOLDER
$ cd ArduinoStudio/
$ npm install --build-from-source
$ cp -r node_modules/grunt-contrib-jasmine .grunt
$ grunt build
```

and please sure you don't get any error during the whole process since this is the first code assembly you will be needing in the next step. Once done, switch to the **brackets-shell** folder :

```
cd ../brackets-shell
```

and then run :

```
$ npm install --build-from-source
$ grunt setup
$ grunt full-build
```

once the build has finished, you will find the skeleton of your new **.app** in this folder :

```
$BRACKETS_SHELL_FOLDER/installer/staging/mac/ArduinoStudio.app
```

### How to clean

If something goes wrong or if you just want to, you can always start from scratch by following these simple steps :+1: 

* Clean **ArduinoStudio** build :
```
$ cd ArduinoStudio/
$ grunt clean
```
* Clean **brackets-shell** build : 
```
$ cd brackest-shell/
$ grunt clean
$ grunt cef-clean
$ grunt node-clean
$ rm -rf node_modules
```