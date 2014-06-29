Welcome to the wlc-webapp wiki!

## Release wlc-webapp
Prepare the release of WLC:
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