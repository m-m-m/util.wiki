# Maven Site
In order to build the [[projects maven site|http://m-m-m.sourceforge.net/]] follow these steps:
* be sure you have the code up to date
* call ``mvn clean install``
* call ``mvn site``
* call ``mvn site:deploy``
* review the result in ``target/mmm-site``
* create a new shell at sourceforge
``ssh -t hohwille,m-m-m@shell.sourceforge.net create``
* synchronize the result to sourceforge (in ``ssh-agent bash`` with ``ssh-add`` to private key)
``rsync -rvzP --chmod=a+r,g+r --delete target/mmm-site/ hohwille@shell.sourceforge.net:./htdocs/``