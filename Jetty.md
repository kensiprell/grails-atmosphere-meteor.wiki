### Jetty

The current [Jetty Plugin](http://www.grails.org/plugins/jetty) installs Jetty 7 with the Servlet 2.5 API, and the plugin requires the Servlet 3.0 API. Functional tests and the run-war command fail with the Jetty Plugin and Grails 2.3. The atmosphere-meteor plugin automatically resolves the issues with functional testing and the run-war command.
 
You can update your Jetty version by modifying your BuildConfig.groovy:

```
dependencies {
	// other dependencies
	def jettyVersion = "8.1.13.v20130916"
	provided(
		"org.eclipse.jetty:jetty-http:$jettyVersion",
		"org.eclipse.jetty:jetty-server:$jettyVersion",
		"org.eclipse.jetty:jetty-webapp:$jettyVersion",
		"org.eclipse.jetty:jetty-plus:$jettyVersion",
		"org.eclipse.jetty:jetty-security:$jettyVersion",
		"org.eclipse.jetty:jetty-websocket:$jettyVersion",
		"org.eclipse.jetty:jetty-continuation:$jettyVersion",
		"org.eclipse.jetty:jetty-jndi:$jettyVersion"
	) {
   		excludes "commons-el","ant", "sl4j-api","sl4j-simple","jcl104-over-slf4j"
   		excludes "xercesImpl","xmlParserAPIs", "servlet-api"
   		excludes "mail", "commons-lang"
   		excludes([group: "org.eclipse.jetty.orbit", name: "javax.servlet"],
           	[group: "org.eclipse.jetty.orbit", name: "javax.activation"],
           	[group: "org.eclipse.jetty.orbit", name: "javax.mail.glassfish"],
           	[group: "org.eclipse.jetty.orbit", name: "javax.transaction"])
	 }
	 // other dependencies
}

plugins {
	// other plugins
	runtime(":jetty:2.0.3") {
		excludes "jetty-http", "jetty-server", "jetty-webapp" 
		excludes "jetty-plus", "jetty-security", "jetty-websocket"
		excludes "jetty-continuation", "jetty-jndi"
	}
	// other plugins
}
```
I have also tested the plugin using the settings below:

```
dependencies {
	// other dependencies
	provided(
		"org.eclipse.jetty.aggregate:jetty-all:8.1.13.v20130916"
	) {
   		excludes "commons-el","ant", "sl4j-api","sl4j-simple","jcl104-over-slf4j"
   		excludes "xercesImpl","xmlParserAPIs", "servlet-api"
   		excludes "mail", "commons-lang"
   		excludes([group: "org.eclipse.jetty.orbit", name: "javax.servlet"],
           	[group: "org.eclipse.jetty.orbit", name: "javax.activation"],
           	[group: "org.eclipse.jetty.orbit", name: "javax.mail.glassfish"],
           	[group: "org.eclipse.jetty.orbit", name: "javax.transaction"])
	 }
	 // other dependencies
}

plugins {
	// other plugins
	runtime(":jetty:2.0.3") {
		excludes "jetty-all"
	}
	// other plugins
}
```

You should also add the following to your BuildConfig.groovy to remove the Jetty 7 jars from the war file: 

```
grails.war.resources = { stagingDir, args -> 
    delete(file: "${stagingDir}/WEB-INF/web-jetty.xml") 
    delete(file: "${stagingDir}/WEB-INF/jetty-all-7.6.0.v20120127.jar") 
} 
```

You can change the Jetty log level by adding a line to your application's grails-app/conf/Config.groovy in the appropriate place. For example, to set the level to error:

```
error "org.eclipse.jetty"
```
