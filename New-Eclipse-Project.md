These are the steps needed to create a new Eclipse project that uses the Yada Framework.

* Add the Buildship plugin to Eclipse
* Add a Tomcat server to Eclipse
* Clone the yadaframework git repository locally
* Import the Yada projects in Eclipse from the local git clone with "File > Import… > Gradle > Existing Gradle project"
* Create a local git repository to store your own sources
* Create a new Gradle project in the workspace (let's call it "ExamplePrj")
  * Delete any example files that might have been created, like "Library.java"
* Share ExamplePrj to git so that Eclipse moves all files to the git location: "Team > Share Project..." (No need to commit yet)
* Edit .gitignore in the root of ExamplePrj to look like the following:

```
/.gradle/
/build/
/bin/
/.settings/
/.classpath
/.project
```

* Replace build.gradle with the following:
```
ext.acronym = 'myprj'
apply plugin: 'war'
apply plugin: 'eclipse-wtp'
buildscript {
	repositories {
		mavenLocal()
	}
	dependencies {
		classpath 'net.yadaframework:YadaTools:+'
	}                    
}
apply plugin: 'net.yadaframework.tools'

yadaInit {
	projectName = rootProject.name
	acronym = project.acronym
	basePackage = 'com.example'
	dbPasswords = ['dev': 'mydevpwd', 'col': 'mycolpwd', 'prod': 'myprodpwd']
}
```

* Replace settings.gradle with the following:
```
rootProject.name = 'ExamplePrj'
include 'YadaWeb'
project(':YadaWeb').projectDir = "../../yadaframework/YadaWeb" as File

```
This assumes that you cloned the yadaframework repository in the same folder of your project repository, like:
```
basefolder
     |--------- exampleProject
                      |--------- .git
                      |--------- ExamplePrj
     |--------- yadaframework
                      |--------- .git
                      |--------- YadaWeb
```

