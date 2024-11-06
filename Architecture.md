# Technical details
* Reactive, responsive browser front end, coded using [[Angular|https://v17.angular.io/docs]]/[[Typescript|https://www.typescriptlang.org/]] built on [[Bootstrap|https://getbootstrap.com/]], supporting mobile as well as desktop.
* [[Spring|https://spring.io/]]/[[Java|https://www.java.com/en/]] backend exposing a [[REST API|https://en.wikipedia.org/wiki/Representational_state_transfer]]
* [[Postgres|https://www.postgresql.org/]] database and [[Elastic Search|https://www.elastic.co/]] for fast text searching
* Deployed using [[AWS Fargate|https://aws.amazon.com/fargate/]] to provide a robust, dynamically scalable, 24x7 service
* Tight integration with [[Google Drive|https://www.google.com/drive/]] for secure document storage and [[Salesforce|https://www.salesforce.com/]] for process tracking and reporting
* Software repository on [[GitHub|https://github.com/]]

# Spring with Intellij

A great way of creating new Spring Boot applications is by using [Spring Initializr](https://start.spring.io/). 
Running that from the website asks a bunch of questions of what kind of app you are creating and then generates a minimal set of application source code, zipped up, configured with all dependencies and some simple sample code.

Unfortunately when you add that generated code to Intellij, it still takes a bit of configuration before Intellij configures itself to compile and run the code.

One way around that is to use Intellij's built in [Spring support](https://www.jetbrains.com/help/idea/spring-support.html)- including the [Spring Initializr Wizard](https://www.jetbrains.com/help/idea/your-first-spring-application.html).   

You can extra dependencies to an existing project with [Edit starters](https://www.jetbrains.com/help/idea/spring-boot.html#edit-starter) by clicking Edit starters when looking at the dependencies section of your gradle file.

