A general list of techdebt only ordered only by when I decided to document them.  Technical debt, much like financial debt, doesn't go away; indeed they compound. 

*  [PropertySerializer](https://github.com/johrstrom/cloud-meter/blob/master/cloud-meter-core/src/main/java/org/apache/jmeter/json/serializers/PropertySerializer.java) has a bunch of TODOs in it.
* I'm currently implementing ModelInitialziers, but no tests exist for what goes on in AbstractModelInitizer which all sublcasses currently call 1 function from.