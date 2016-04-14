The interview will be approximately one hour of pure development time, so think of it less as an interview and more as an audition.

The candidate will either bring her own laptop with her preferred IDE, or be provided with a workstation on site.

If bringing her own laptop, the candidate will need:
* Java SE SDK installed (6 or higher)
* An IDE with the github project set up

The interviewer will briefly discuss which functionality will be attempted for the interview, as well as a brief overview of the technologies and how the current application works.  The javadoc should be helpful here.  (Run `./gradlew javadoc`)

**NOTE**: Don't worry too much about all the surrounding technologies (Spring Boot, Gradle, Jersey, etc).  There should be enough patterns established so that you can copy bits of the application if you need changes in these areas.  Most of the emphasis will be on writing plain old Java, in the application and the tests.  That being said, if the candidate knows any of the peripheral and enabling technologies and sees how to improve things with them, go for it!

Possible functionality to work on during the interview:
* As a user, I can only add tweets of 140 characters or less
* As a user, I can search for tweets by keyword
* As a user, I can follow other users, so that I can be made aware of when they add new tweets.
* As a user, I can see who is following me.
* As a user, I can see who I am following.
* As a user, I can stop following a user.
* As a user, I can see all the tweets authored by all the users I'm following.
* Better API organization / RESTful resource design