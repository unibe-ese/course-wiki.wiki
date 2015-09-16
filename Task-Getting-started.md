## 1. Registration

To register for a project, you must

* Create an account on **github.com** (if you already have one, you can reuse it) 
* Create an account on **trello.com** (if you already have one, you can reuse it) 
* Fill out the [ESE registration form](https://docs.google.com/forms/d/1bDCa9FH0USYnAshc2trGnSM-PtYU0bl5GfNyHgC66WM/viewform) 

The registration will close on **Sunday 20. @ 23.59**. <br>
The groups will be communicated in the following days.

## 2. Code: Environment setup 

* install <a href="https://www.eclipse.org/downloads/">eclipse</a> (EE edition)
* install <a href="http://maven.apache.org/download.cgi">maven</a>
* create a project from the archetype [co.ntier:spring-mvc-archetype](https://maven-repository.com/artifact/co.ntier/spring-mvc-archetype/1.0.2) 
* add support for Jetty in your POM.xml file (<a href="http://www.eclipse.org/jetty/documentation/9.0.0.M3/jetty-maven-plugin.html">tutorial</a>)  
* deploy your application with a valid goal (jetty:run).
* test the deployed application in your browser (http://localhost:8080)
* save the project on github in a repo named `ese2015_hello`. Use the same account that you mentioned when filling out the registration web form. 	

Recommended readings for maven: 
* <a href="http://maven.apache.org/archetype/maven-archetype-plugin/usage.html">How to install an archetype</a>
* <a href="http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html">Maven in 5 min</a>

Recommended readings for github: 
* [Troubleshooting SSH issues](http://help.github.com/troubleshooting-ssh/)
* [Working with remotes](http://help.github.com/remotes/)
* [Forking a project](http://help.github.com/forking/)