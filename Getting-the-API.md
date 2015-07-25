###From `build/libs/`:

To get prebuilt JARs, visit `build/libs/` and you will find a JAR file something like `Java-API-full-1.0-SNAPSHOT.jar`. You can add this as an external library to your project.

###Building yourself

To build the API yourself, you require **JDK 1.7 +**. There are currently no plans to support 1.6 and below as they are outdated.

Running **`gradlew fatJar`** will give you the API JAR which can be found in `build/libs/`.

If you encounter any problems when running this command on **unmodified source code** (i.e. code that has been cloned and untouched) then run **`gradlew fatJar --debug`** and create an issue with the output.