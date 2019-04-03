## General Setup
### Gradle
* Preferably use Gradle Wrapper distributed with project sources (or install Gradle version 5.0+)
### PostgreSQL
* download and install PostgreSql db ver 10.7.1+


***
* add SSH key
* git clone git@github.com:Mogusam/ChallengeTracker.git
* import server-app with gradle
* change spring.datasource.url, spring.datasource.username, spring.datasource.password, server.port in resourse/application.properties
* create local database with name 'challenge_tracker'