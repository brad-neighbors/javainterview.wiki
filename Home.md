# Overview
This github project contains java web application code for the purpose of conducting and on-site, pair programming [interview](wiki/The-interview).

The problem domain should be familiar to most: it's a microblogging application (Twitter).

# Technologies
* Java
* RESTful web services (using Spring MVC)
* Spring Transactions
* Liquibase (for database migrations)
* H2 Database
* JPA (annotations and entity manager) for persistence.
* Spring REST client (for testing against the RESTful web services)
* Gradle
* Jetty
* TestNG

# Pre-requisites:
* Java SE SDK (6 or higher)

# Learning more

Fetch the code from github

Source documentation:
* `./gradlew javadoc`
* open build/docs/javadoc/index.html

Run tests:
* `./gradlew clean test`

Run app:
* `./gradlew jettyRun`
* open web browser to http://localhost:8080/javainterview/