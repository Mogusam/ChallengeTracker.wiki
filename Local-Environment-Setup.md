## General Setup

### JAVA
App use  java 11
For local start applicatiob with alternate jdk (non JAVA_HOME and non in path) should using
`gradlew :server-app:bootRun  -Dorg.gradle.java.home=C:\Path\to\jdk`


### Gradle
* Preferably use Gradle Wrapper distributed with project sources (or install Gradle version 5.0+)
### PostgreSQL
* download and install PostgreSql db ver 10.7.1+
* change spring.datasource.url, spring.datasource.username, spring.datasource.password, server.port in resourse/application.properties
* create local database with name 'challenge_tracker'

***
* add SSH key
* git clone git@github.com:Mogusam/ChallengeTracker.git
* import server-app with gradle


***
## UI part
install node and npm

update  current versions in **`node`** sections in main `build.gradle`

install react modules:
* `npm install classnames --sav`
* `npm install -S react-ga`
* `npm install -S react-router-dom`
* `npm install node-sass`

see this list and short describe here:
_webapp/npm_modules_install.me_

As a UI core  we choose cruip template. See documentation here: [cruip framework documentation]( https://docs.cruip.com/)
