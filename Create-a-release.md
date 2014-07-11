## README

There are three important commands which will be needed to create or rollback a release:

```
mvn release:prepare <- will create backup files (in case a rollback is needed)
mvn release:clean <- removes backup files
mvn release:rollback <- can only be done if "clean" has not been executed!
```

So if something goes wrong during the release (for example you typed in ```wlc-webapp\0.0.14``` instead of ```wlc-webapp/0.0.14```), then you should IMMEDIATELY execute ```mvn release:rollback``` BEFORE executing other commands like ```mvn release:clean```. 

The ```clean``` command will make an automatic rollback impossible so you have to revert the changes in the ```pom.xml``` file (which will be done during the release process) manually.

**More info:**
 * [Prepare a Release](http://maven.apache.org/maven-release/maven-release-plugin/examples/prepare-release.html)

**Note:**
 * On Windows you should close your IDE or stop the project if it is running because this can have issues while building the release (files can be locked for example).

## Release label
It is important that you write a ```/``` between the artifact id and the version number.

**Example:**

The console will suggest ```wlc-webapp-0.0.14``` but you should use ```wlc-webapp/0.0.14```. This is HIGHLY IMPORTANT.

**Screenshot:**

![](http://s1.directupload.net/images/140704/mehf8itw.png)

## Release wlc-webapp
Prepare the release:
```
mvn release:clean
mvn release:prepare 
```
If everything is fine use:
```
mvn release:perform -Drelease.arguments="-Dmaven.deploy.skip=true"
```
otherwise:
```
mvn release:rollback
```