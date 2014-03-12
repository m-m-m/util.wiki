Here is a list of external bugs we struggle with or are begged in any way. You might want to support in any way (voting, commenting, fixing, etc.).

## Maven and ecosystem
* [MNG-1683](http://jira.codehaus.org/browse/MNG-1683) - type zip for packaging ?
* FIXED [MNG-5181](http://jira.codehaus.org/browse/MNG-5181) - New resolution from local repository is very confusing
* [MFINDBUGS-81](http://jira.codehaus.org/browse/MFINDBUGS-81) - Unable to provide references to "resources"
* [MNG-4161](http://jira.codehaus.org/browse/MNG-4161) - possibility to omit version in dependency of same project
* [MNG-2971](http://jira.codehaus.org/browse/MNG-2971) - Variables are not replaced into installed pom file
* WONTFIX [MSITE-177](http://jira.codehaus.org/browse/MSITE-177) - Docs are not updated if only site.xml changed
* FIXED [MNG-4184](http://jira.codehaus.org/browse/MNG-4184) - maven fails with cyclic dependency
* FIXED [SUREFIRE-560](http://jira.codehaus.org/browse/SUREFIRE-560) - tests with @Ignore are treated as "unsuccessful"
* FIXED [SUREFIRE-562](http://jira.codehaus.org/browse/SUREFIRE-562) - Exorbitant long site-build since surefire 2.4
* FIXED [MOJO-1368](http://jira.codehaus.org/browse/MOJO-1368)- unable to find resource 'VM_global_library.vm'
* NOT-A-BUG [MJAVADOC-245](http://jira.codehaus.org/browse/MJAVADOC-245) - Aggregate does not work
* FIXED [MCHECKSTYLE-105](http://jira.codehaus.org/browse/MCHECKSTYLE-105) - Update to Checkstyle 5.0
* [MCHANGELOG-67](http://jira.codehaus.org/browse/MCHANGELOG-67) - Add parameter to allow errors during build (for offline mode)
* FIXED [MNG-2741](http://jira.codehaus.org/browse/MNG-2741) - Meaningless error message: "Error transferring file"
* FIXED [MSOURCES-44](http://jira.codehaus.org/browse/MSOURCES-44) - If project doesn't contain sources (contains only test sources) source:jar will fail
* [MECLIPSE-469](http://jira.codehaus.org/browse/MECLIPSE-469) - CLONE -mark contents of "target" directory as derived
* FIXED [MNG-3385](http://jira.codehaus.org/browse/MNG-3385) - PluginManagement does not work for report-plugins
* FIXED [MCHANGES-190](http://jira.codehaus.org/browse/MCHANGES-190) - HTML in changes.xml stopped working
* [MNG-2172](http://jira.codehaus.org/browse/MNG-2172) - dependencyManagement.dependency.version's are not used when evaluating plugin.dependencies.dependency
* [PLXUTILS-37](http://jira.codehaus.org/browse/PLXUTILS-37) - Ability to pick items from a list in a property declaration.
* [MNG-2496](http://jira.codehaus.org/browse/MNG-2496) - dependencyManagement not used for dependencies in plugin section.
* [SCM-585](http://jira.codehaus.org/browse/SCM-585) - "repository cannot be null" on ScmManager.makeProviderScmRepository(String, File)
* [SUREFIRE-478](http://jira.codehaus.org/browse/SUREFIRE-478) - Specifying aggregate plus an outputDirectory results in an empty surefire-report.html file 
* [JAVANCSS-53](http://jira.codehaus.org/browse/JAVANCSS-53) - Can't parse Java 1.7 code 

##M2E
* [382797](https://bugs.eclipse.org/bugs/show_bug.cgi?id=382797) - Getting "Could not transfer artifact" for artifacts already in local repo
* [373023](https://bugs.eclipse.org/bugs/show_bug.cgi?id=373023) - Build path specifies execution environment JavaSE-1.x

##Checkstyle
* [1671882](http://sourceforge.net/tracker/?func=detail&atid=397078&aid=1671882&group_id=29721) - Throwable occured (generic Exceptions)
* [2791544](http://sourceforge.net/tracker/?func=detail&atid=397078&aid=2791544&group_id=29721) - Custom javadoc tags ...
* [29721](http://sourceforge.net/tracker/?func=detail&atid=397078&aid=1155921&group_id=29721) - RequireThis requires adding "this." to static members

##Eclipse
* [338759](https://bugs.eclipse.org/bugs/show_bug.cgi?id=338759) -  The 'Suspend all validators' checkbox under Window > Preferences > Validation does not suspend validators
* [128661](https://bugs.eclipse.org/bugs/show_bug.cgi?id=128661) - Completion on type in javadoc formal references should not add import
* [383942](https://bugs.eclipse.org/bugs/show_bug.cgi?id=383942) - [formatter] Javadoc formatter bugs (extra whitespaces and wrapped periods)
* [252120](https://bugs.eclipse.org/bugs/show_bug.cgi?id=252120) - raw type diagnostic not coherent with javac one
* FIXED [281609](https://bugs.eclipse.org/bugs/show_bug.cgi?id=281609) - "Javadoc: Invalid reference" warning for @link to Java package

##GWT
* RESOLVED [6919](http://code.google.com/p/google-web-toolkit/issues/detail?id=6919) - Compliation time java.lang.IncompatibleClassChangeError
* FIXED [3404](http://code.google.com/p/google-web-toolkit/issues/detail?id=3404) - Support Class.getSimpleName()
* FIXED [8220](http://code.google.com/p/google-web-toolkit/issues/detail?id=8220) - Support for java.lang.reflect.Type
* [1054](http://code.google.com/p/google-web-toolkit/issues/detail?id=1054) -  	Serialize final fields in GWT-RPC
* [7224](http://code.google.com/p/google-web-toolkit/issues/detail?id=7224) - Upgrade Jetty dependency
* [5068](http://code.google.com/p/google-web-toolkit/issues/detail?id=5068) - Please add support for Object#clone()
* [2732](http://code.google.com/p/google-web-toolkit/issues/detail?id=2732) - TAB escapes modal dialog box and gets stuck at next element
* [3954](http://code.google.com/p/google-web-toolkit/issues/detail?id=3954) - click handler does not work when sinkevents is used (call to super was made)
* [4549](http://code.google.com/p/google-web-toolkit/issues/detail?id=4549) - request for HasInputHandlers (onInput event)
* WORKAROUND [[Can't use slf4j on hosted mode|https://groups.google.com/forum/?hl=kyJf8cf4628f84eda&fromgroups#!msg/google-web-toolkit/yighPQFjIIc/2k74KEbP-HQJ]]
* FIXED [Server class could not be found in the web app](https://groups.google.com/forum/?hl=kyJf8cf4628f84eda&fromgroups#!topic/google-web-toolkit/fl-vHvCB3gI)
* [3042](https://code.google.com/p/google-web-toolkit/issues/detail?id=3042) - RichTextToolbar not in GWT
* [1971](http://code.google.com/p/google-web-toolkit/issues/detail?id=1971) - Need table capability in RichTextArea
* [8323](http://code.google.com/p/google-web-toolkit/issues/detail?id=8323) -  setTabIndex(-1) not working when attached
* [5252](https://code.google.com/p/google-web-toolkit/issues/detail?id=5252) - java.lang.IncompatibleClassChangeError Found interface com.google.gwt.user.client.Element, but class was expected

##Spring
* [SPR-1358](https://jira.springsource.org/browse/SPR-1358) - ${...} placeholders support for import only works on system properties

##Hibernate
* [HHH-8958](https://hibernate.atlassian.net/browse/HHH-8958) - Hibernate reflection bugs with generics

##Java
* [MJAVADOC-308](http://jira.codehaus.org/browse/MJAVADOC-308) - OutOfMemoryError
* [4910812](http://bugs.sun.com/bugdatabase/view_bug.do?bug_id=4910812) - Enhance Hot Code Replacement
* [1059797](http://bugs.sun.com/bugdatabase/view_bug.do?bug_id=1059797) - Duplicate Method in Class.getDeclaredMethods() if return type overridden

##Validation
* [BVAL-252](https://hibernate.atlassian.net/browse/BVAL-252) - Improve support for the creation of constraint libraries
* [BVAL-225](https://hibernate.atlassian.net/browse/BVAL-225) - Propose ability to provide default resource bundles (for a constraint definition provider)

##Web-Technology (Browsers)
* Chrome: [152375](https://code.google.com/p/chromium/issues/detail?id=152375) - Add drop down toggle on input tag with datalist, see also [here](http://stackoverflow.com/questions/16133661/programmatically-make-datalist-of-inputtype-url-appear-with-javascript).
* Chrome: [17325](https://code.google.com/p/chromium/issues/detail?id=17325) - unsafe javascript attempt to access frame not caught with try catch

##Sonar
* [SONAR-4536](http://jira.codehaus.org/browse/SONAR-4536) - Use every available "sonar.*" property when running an analysis with Maven
* [SONAR-2055](http://jira.codehaus.org/browse/SONAR-2055) - Copied rule can't be restored from profile backup
* [SONAR-1980](http://jira.codehaus.org/browse/SONAR-1980) - When Findbugs is launched but the target/classes directory is empty, the analysis should not fail