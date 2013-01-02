# Maven deploy
In order to deploy project artifacts to [[maven central repo|http://repo1.maven.org/maven2/net/sf/m-m-m/]] follow these steps:

* prepare the release (run tests, remove snapshot versions, etc.). E.g.
``mvn pom:refactor -Doverwrite=true -DxmlEncoding=UTF-8 -DartifactId=mmm-util-core -DnewVersion=3.0.0``
* commit the changes
* create a tag (&lt;module>/&lt;version>)
* perform a build for deployment (you need the PGP key and pgp/gpg installed)
``mvn clean deploy -P mmm.deploy``
* go to [[https://oss.sonatype.org/]] and login to verify that the deployed bundle appears in the queue
* click on ``close`` to verify and close the queue
* click on ``release`` to release the queue so it will be staged to central
* For further details see [[OSSRH guide|https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide]]