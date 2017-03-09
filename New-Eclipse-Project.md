These are the steps needed to create a new Eclipse project that uses the Yada Framework.

* Add the Buildship plugin to Eclipse
* Add a Tomcat server to Eclipse
* Clone the yadaframework git repository locally
* Import the Yada projects in Eclipse from the local git clone with "File > Import… > Gradle > Existing Gradle project"
* Create a local git repository to store your own sources
* Create a new Gradle project in the workspace (let's call it "ExamplePrj")
  * Delete any example files that might have been created, like "Library.java"
* Share ExamplePrj to git so that Eclipse moves all files to the git location: "Team > Share Project..."
* Edit .gitignore in the root of ExamplePrj to look like the following:

```
/.gradle/
/build/
/bin/
/.settings/
/.classpath
/.project
```

* 