# Maven Site
In order to build the [[projects maven site|http://m-m-m.sourceforge.net/]] follow these steps:
* be sure you have the code up to date
* call ``mvn clean install``
* call ``mvn site``
* call ``mvn site:stage-deploy -DstagingDirectory=target/staging``
* review the result in ``target/staging``
* create a new shell at sourceforge
``ssh -t hohwille,m-m-m@shell.sourceforge.net create``
* synchronize the result to sourceforge
``rsync -rvzP --delete <source> hohwille@shell.sourceforge.net:./htdocs/``