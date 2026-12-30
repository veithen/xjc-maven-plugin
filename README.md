# xjc-maven-plugin

This is a simple (i.e. not feature complete) alternative to [jaxb2-maven-plugin](https://www.mojohaus.org/jaxb2-maven-plugin/Documentation/v2.5.0/), [maven-jaxb2-plugin](https://github.com/highsource/maven-jaxb2-plugin) and [cxf-xjc-plugin](http://cxf.apache.org/cxf-xjc-plugin.html). It grew out of the need to have a Maven plugin for xjc satisfying the following requirements:

*   It must have separate goals to generate main and test sources (maven-jaxb2-plugin does not) and generated test sources must be added correctly to the Maven project (jaxb2-maven-plugin [did not](https://github.com/apache/axis-axis2-java-core/commit/68cad800a62fccf00db7df2eb870e09c87c2b4e1), until [fixed](https://github.com/mojohaus/jaxb2-maven-plugin/commit/9357430b83b791ef51c024dcffc4f892e0a93f27) in 3.2.0).

*   It must works out of the box with recent Java versions (At the time of writing, cxf-xjc-plugin did not; jaxb2-maven-plugin was [fixed](https://github.com/mojohaus/jaxb2-maven-plugin/issues/138) in 2.5.0).

*   It shouldn't fork a new VM to invoke xjc.

Note that this plugin is affected by [MNG-6506](https://issues.apache.org/jira/browse/MNG-6506).
