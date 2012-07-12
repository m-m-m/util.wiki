# Developer Guide
This project aims to produce high quality software. Therefore it is very important that the code is well designed, documented and tested. No sub-project should be released (as official version) if it has NOT been tested intensively (though it can obviously still have bugs).
## Maven
The project is using [[maven|http://maven.apache.org]] as build- and management-tool. Therefore the maven conventions apply to this project. If you are NOT familiar with maven please read the following guides: 
* [[Getting started|http://maven.apache.org/guides/getting-started/index.html]]
* [[Project layout|http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html]]

## Code Style
The code produced by this project follows a common code-style. To check these rules, configurations for checkstyle and eclipse are provided (see Setup). Further there are additional rules to follow:
* Names for classes and interfaces are english words that describe the type briefly. They are in the typical caml case (e.g. AbstractWidget). Shortcuts and acronyms are NOT capitalized as part of names (e.g.``XmlUtil`` and not <tt><s>XMLUtil</s></tt>).
* There are no artificial conventions for names of interfaces (like ``I`` as prefix or ``IF`` as suffix). The interfaces should have the nice names while implementations may be named artificial (``*Impl``).
* The code should be well documented using javadoc. It does NOT help just to satisfy checkstyle with some generated javadoc nonsense. Please help to maintain the javadoc of the code and make it precise. Make intensive use of the ``{@link FooClass}`` constructs to specify what you are talking about.

## Components
This project follows the principle of a component-oriented-design. So what is a component? First of all a common definition:

> "A component is a reusable piece of software that offers its functionallity through a well-defined and self-contained API. Its implementation is therefore exchangeable and can be composed using other components."

While such definition is easily agreed by most developers it is still very unprecise. If you want to drag the term component down to the code, one might mean some specific interface another one thinks about the content of a java-package. The following section defines rules that help to track this down to the code and give it a common structure. However the most important part about the design is how functionallity is grouped and exposed in the API, what can never be expressed or checked by formal rules. 

## Packages
The projects package namespace is ``net.sf.mmm``. All packages should be sub-packages of this namespace. Each logical unit of code declares a specific package (say ``net.sf.mmm.foo``) and is devided into the following subpackages:

* ``api``<br/>contains the API and consists of interfaces and exception classes. It may also contain simple container classes (e.g. event-classes or maybe java-beans). Once released, this API should be stable. It may be extended but existing types and methods should NOT be changed or removed.
    The ``api`` code must NOT import classes from ``base`` or ``impl`` packages.
* ``base`` contains the basic implementation of the API. It is typically the common bridge between the API and exchangeable implementations. Therefore it contains abstract classes that implement parts of the API that are NOT intended to be realized in a different way. If someone outside this project wants to write a custom implementation, he is supposed to extend these classes rather than directly implementing the API interfaces. If in some specific circumstance the API has to be extended, compatibility can be gained by covering this in the base implementation.
    Additionally base packages may contain non-abstract classes or simple implementations that can be instantiated by end-users directly. However they should be used via the API afterwards and such classes are potentially less stable than the API.
    The base code must NOT import classes from impl packages.
* ``impl`` contains the implementation(s) of the API. It should NOT be used by the end-user (directly in the code). It may change internaly in subsequent releases.
* ``-`` The package itself (example was ``net.sf.mmm.foo``) may also contain classes. This can be an NlsBundle that contains messages that can be localized. Such class should only be used by code below this package.
