### How to build

So, for starters, assuming that your folder where all the three main repositories have been cloned into is **WORK_FOLDER**, then follow these steps : 

```
$ cd $WORK_FOLDER
$ cd ArduinoStudio/
$ npm install --build-from-source
$ cp -r node_modules/grunt-contrib-jasmine .grunt
$ grunt build
```

and please sure you don't get any error during the whole process. Then switch to the **brackets-shell** folder :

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