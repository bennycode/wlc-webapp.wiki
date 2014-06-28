Welcome to the wlc-webapp wiki!

## Deploy webapp
```
mvn release:clean
mvn release:prepare mvn release:perform -Drelease.arguments="-Dmaven.deploy.skip=true
```