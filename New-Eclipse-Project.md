The following procedure will guide you through the creation of a new Eclipse project for your web app.
At the end you will have a Web Project that can be run in a Java EE server (e.g. Tomcat) with all the needed layers set up and ready for customization:
* Database access layer with transactions (Hibernate / JPA / Spring)
* Web application controller (Spring)
* Page templates (Thymeleaf)
* Security (Spring)

You will also have a basic deployment procedure already set up:
* Database schema generator
* Configurations for development, test and production
* Deployment script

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

eclipse {
	wtp {
    	    component {
		contextPath = '/'
	    }
	    facet {
		facet name: 'jst.web', version: '3.1'
		// This is a workaround to remove the old facet from 
		// .settings/org.eclipse.wst.common.project.facet.core.xml
		def oldJstWebFacet = facets.findAll {
                    it.name == 'jst.web' && it.version == '2.4'
                }
                facets.removeAll(oldJstWebFacet)
	    }
	}
}

yadaInit {
	projectName = rootProject.name
	acronym = project.acronym
	basePackage = 'com.example'
	dbPasswords = ['dev': 'mydevpwd', 'tst': 'mytstpwd', 'prod': 'myprodpwd']
	envs=['dev', 'tst', 'prod']
}
```

(wtp syntax [here](https://docs.gradle.org/current/dsl/org.gradle.plugins.ide.eclipse.model.EclipseWtpComponent.html) and [here](https://docs.gradle.org/current/dsl/org.gradle.plugins.ide.eclipse.model.EclipseWtpFacet.html))

The default environments are "dev" for "Development", "tst" for "Test" and "prod" for "Production". You can rename them (or also add/remove some) using the "envs" property as shown above, but the envs array must always have the "development" environtment first and the "production" environment last in order to produce a correct configuration.xml file. For a list of all other options for the yadaInit task see `/YadaTools/src/main/groovy/net/yadaframework/tools/YadaProject.groovy`

* Replace settings.gradle with the following:
```
rootProject.name = 'ExamplePrj'
include 'YadaWeb'
project(':YadaWeb').projectDir = "../../yadaframework/YadaWeb" as File

```
This assumes that you cloned the yadaframework repository in the same root folder of your project repository, like:
```
rootfolder
     |--------- exampleProject
                      |--------- .git
                      |--------- ExamplePrj
     |--------- yadaframework
                      |--------- .git
                      |--------- YadaWeb
```
This setup is needed to use YadaWeb class files directly instead of going through the jar, and is handy when you plan to work on the YadaWeb sources to fix and improve them.

* ensure you have these folders in your project before the next step:
  * `src/main/java`
  * `src/main/webapp`
* run `gradle -q eclipse`, either from a command prompt or from the "Eclipse gradle tasks" view (under Gradle Tasks > ExamplePrj > ide > eclipse)
* run the "YadaTools - uploadArchives" gradle task so that the latest version of the YadaTools library is loaded to the local maven repository. The task should already be available in "Run > Run Configurations..." but can also be run from the command line with `gradle uploadArchives` from inside the YadaTools project folder
* from the "ExamplePrj" folder run the task `gradle yadaInit`
  * This task will add the java core Spring configuration and some default files that will have to be either deleted or customised
  * You can run the task multiple times and it will never overwrite existing files: to revert a change, delete the file and run the task again
* edit the generated .xml/.html files to suit your needs. You can skip the "tst" and "prod" files until you're ready to deploy to a test/production server
  * the `env/dev` and `env/prod` folders now have a couple of script files that you can use to create the initial database and db user
  * the `/src/main/resources/template/email` folder now contains some typical email templates that you can decide to delete or customize
* add the following to your build.gradle file:
```
compileJava.options.encoding = 'UTF-8'
compileTestJava.options.encoding = 'UTF-8'

def YadaWebLib = "$projectDir/../../yadaframework/YadaWeb";

repositories {
	jcenter()
	mavenLocal()
	mavenCentral()
}

dependencies {
	compile	project('YadaWeb')
	
	compile	'org.springframework:spring-webmvc:4.+',
		'org.springframework:spring-context-support:4.+',
		'org.springframework.data:spring-data-jpa:1.+',
		'org.springframework.security:spring-security-web:4.+',
		'org.springframework.security:spring-security-config:4.+',
		'org.hibernate:hibernate-entitymanager:5.+',
		'org.hibernate:hibernate-validator:5.+',
		'org.thymeleaf:thymeleaf-spring4:3.+',
		'org.thymeleaf.extras:thymeleaf-extras-springsecurity4:3.+',
		'nz.net.ultraq.thymeleaf:thymeleaf-layout-dialect:2.+', 
		'mysql:mysql-connector-java:5.+',
		'org.apache.commons:commons-configuration2:2.+',
		'org.apache.commons:commons-lang3:3.+',
		'commons-collections:commons-collections:3.+',
		'org.apache.tomcat:tomcat-servlet-api:8.+',
		'commons-fileupload:commons-fileupload:1.+',
		'org.apache.commons:commons-exec:1.3',
		'com.sun.mail:javax.mail:1.+',
		'org.jsoup:jsoup:1.+',
		'com.fasterxml.jackson.core:jackson-annotations:2.+',
		'com.fasterxml.jackson.core:jackson-core:2.+',
		'com.fasterxml.jackson.core:jackson-databind:2.+',
		'joda-time:joda-time:2.+'
	
	// http://search.maven.org/#artifactdetails%7Ccommons-beanutils%7Ccommons-beanutils%7C1.9.2%7Cjar
	runtime 'commons-beanutils:commons-beanutils:1.9.2'
	// http://search.maven.org/#artifactdetails%7Ccommons-jxpath%7Ccommons-jxpath%7C1.3%7Cjar
	runtime 'commons-jxpath:commons-jxpath:1.3'
		
    testCompile 'junit:junit:4.12'
}

task listJars {
	doLast {
		configurations.compile.each { File file -> println file.name }
	}
}
```

* you can add all the dependencies that you need. When you're done, run the `gradle listJars` task to see what jars have been pulled in. Pay attention to any alpha releases that might have sneaked in and remove them by specifying a complete version number for the library
* run either the `gradle eclipse` task again, or more simply click the `Gradle > Refresh Gradle Project` menu item
* create the local database by running the scripts inside `env/dev` (if you're not on windows, just copy the content and adapt it to your platform)
* create the database schema by adding the following to `build.gradle` and running the `gradle dbSchema` task:
```
configurations {
	hibtools
}

dependencies {
	hibtools (project('YadaWeb')) {
		exclude group: 'org.hibernate' // Just in case the hibernate version differs
	}
	hibtools files("$buildDir/classes/main")
	hibtools 'org.hibernate:hibernate-tools:5.+',
		'mysql:mysql-connector-java:5.+',
		'ch.qos.logback:logback-classic:1.+',
		'org.springframework.security:spring-security-web:4.+'
}

task dbSchema(dependsOn: [classes], type: net.yadaframework.tools.YadaCreateDbSchemaTask) {
	outputfilename = "${acronym}.sql"
}
```
* run the /env/dev/dropAndCreateDatabase.bat (or a linux equivalent) each time you want to create a new empty database with the generated schema
* create a new Tomcat Server in Eclipse and add the ExamplePrj project, then start it
* if the server starts with no errors, you can see the home page placeholder at http://localhost:8080/




