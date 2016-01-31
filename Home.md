1. Create maven project:

mvn archetype:create -DgroupId=com.tutorialspoint.test -DartifactId=helloworld -DarchetypeArtifactId=maven-archetype-webapp

2. Convert to the eclipse compatible project:

mvn eclipse:eclipse -Dwtpversion=2.0