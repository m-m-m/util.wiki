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