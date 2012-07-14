# Maven Site
In order to build the [[projects maven site|http://m-m-m.sourceforge.net/]] follow these steps:
* be sure you have the code up to date
* call ``mvn clean install``
* call ``mvn site``
* call ``mvn site:stage-deploy -DstagingDirectory=target/staging``
* review the result in ``target/staging``
* rsync the result to sourceforge