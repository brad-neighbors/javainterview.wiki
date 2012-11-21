# Overview
This github project contains java web application code for the purpose of conducting and on-site, pair programming interview.

The problem domain should be familiar to most: it's a microblogging application (Twitter).

# Technologies
* RESTful web services (using Spring MVC)
* Spring Transactions
* Liquibase (for database migrations)
* H2 Database
* JPA (annotations and entity manager) for persistence.
* Spring REST client (for testing against the RESTful web services)
* Gradle
* Jetty

# Pre-requisites:
* Java SE SDK
* [Gradle](http://gradle.org/)

# Learning more
* fetch the code from github
* Source documentation:
* * gradle javadoc
* * open build/docs/javadoc/index.html
* Run tests:
* * gradle clean test
* Run app:
* * gradle jettyRunWar
* * open web browser to http://localhost:8080/jglitter

# [Interview](wiki/Interview)