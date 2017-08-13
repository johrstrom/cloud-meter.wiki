This tree is all about the implementation details. 


# Model Initializers
[Model Initializers](https://github.com/johrstrom/cloud-meter/blob/master/cloud-meter-core/src/main/java/org/cloudmeter/model/ModelInitializer.java) take place of the GUI classes in JMeter.

They're responsible for setting properties of the [TestElement](https://github.com/johrstrom/cloud-meter/blob/master/cloud-meter-core/src/main/java/org/apache/jmeter/testelement/TestElement.java) they initialize.  The pattern for initializing both TestElements and their Initializers is simply declaring them as beans in the cloud-meter-server project. No other should child has dependency on Spring other than the server.  TestElement beans get initialized through a single argument function where the argument is the initializer.  They're called from the factory by simpleClassName (i.e., foo.class.getSimpleClassName()).

Here's the only current [Factory](https://github.com/johrstrom/cloud-meter/blob/master/cloud-meter-server/src/main/java/org/cloudmeter/server/util/TestElementFactory.java). 