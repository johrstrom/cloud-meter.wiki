This tree is all about the implementation details. 


# Model Initializers
[Model Initializers](https://github.com/johrstrom/cloud-meter/blob/master/cloud-meter-core/src/main/java/org/cloudmeter/model/ModelInitializer.java) take place of the GUI classes in JMeter.

They're responsible for setting properties of the [TestElement](https://github.com/johrstrom/cloud-meter/blob/master/cloud-meter-core/src/main/java/org/apache/jmeter/testelement/TestElement.java) they initialize.  All ModelInitializers must be a [Bean](https://docs.oracle.com/javase/7/docs/api/java/beans/package-summary.html) or more simply a [Spring Component](https://github.com/spring-projects/spring-framework/blob/master/spring-context/src/main/java/org/springframework/stereotype/Component.java) so that factories may access them as beans. Conversely the TestElement must know the ModelInitializer responsible for it through ```TestElement.MODEL_INITIALIZER``` property.

Here's the only current [Factory](https://github.com/johrstrom/cloud-meter/blob/master/cloud-meter-server/src/main/java/org/cloudmeter/server/util/TestElementFactory.java). 