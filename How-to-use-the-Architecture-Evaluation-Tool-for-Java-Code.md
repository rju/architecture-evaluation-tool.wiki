The architecture evaluation tool (AET) was created to measure the complexity, coupling and cohesion of Java code especially of code generators written in Java. As in such applications libraries, frameworks and glue code is used which may temper with the result, we added the ability to define which classes belong to the code to be measured, defining all else as API. Furthermore, in Java classes are used to express behavior, data or both. The AET allows to mark classes as data classes which are then ignored while computing all metrics.

To better understand how to use the AET, we describe its use with a simple application, the single service JPetStore. Please note JPetStore has almost no cohesion as it is a very simple Web application utilizing struts.

# Prerequisites

* Eclipse Oxygen or newer
* AET plugins installed
  * Version of AET from our repository https://build.se.informatik.uni-kiel.de/eus/se/snapshot/
  * Compiled the plugin yourself, clone the repo with https://github.com/rju/architecture-evaluation-tool.git

## Installing AET from the Repository

* Start Eclipse
* Select **Help** > **Install New Software ...*
* The install dialog opens
* Press the **Add...** button and enter
  * 