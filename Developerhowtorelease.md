# How to release to a new version

###  Create a git branch for release

```console
$ git checkout develop
$ git checkout -b release/v-number
```
### Update the version numbers

Update `version.properties`, `plugin.xml` and `build-release.sh` as in [How to update Version number](/ontop/ontop/wiki/Developerhowtoupdateversion) to a SNAPSHOT version (e.g. 1.12.0-SNAPSHOT)

```console
$ emacs ./build-release.sh
$ emacs ./obdalib-core/src/main/resources/it/unibz/krdb/obda/utils/version.properties
$ emacs ./obdalib-protege41/src/main/resources/plugin.xml
```


### Build maven packages

```
$ mvn release:clean

# Preparing the release will create the new tag in git and automatically push to github
# When 100% sure, you can skip the test by `-Darguments="-DskipTests"`
$ mvn -DperformRelease=true release:prepare

# stage the release
$ mvn release:perform 
```

### Run Build script from server

```console
$ ./build-release.sh 
```
### Test
* Travis-CI
* run ontop-test manually
* run the protege plugin test

### Release

* Deploy the packages to SourceForge.

```console
$ sftp user,ontop4obda@frs.sourceforge.net
$ cd /home/pfs/project/o/on/ontop4obda
# sftp://ghxiao,ontop4obda@frs.sourceforge.net/home/pfs/project/o/on/ontop4obda
``` 

* Stage the artifacts in sonatype
https://oss.sonatype.org 

* Update the document of wiki and ontop website

* Send release emails to several mail lists

### Prepare for next development iteration

Update branches:

Merge the tag for the release to master and the release branch to develop

```console
$ git checkout master
$ git merge v-number # tag

$ git checkout develop
$ git merge release/v-number #branch 
```

### Time for celebration!