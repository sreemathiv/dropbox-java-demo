# Dropbox Business API Java Demo

This project demonstrates how to authenticate with Dropbox using OAuth2
and call one Dropbox Business API (`/team/members/list`).

## Steps Performed
1. Created a Dropbox App in the [App Console](https://www.dropbox.com/developers/apps)
   - App Name: CloudEagle-SaaS-Demo
   - Redirect URI: Postman's default callback URL
   - Enabled Scopes: `team_info.read`, `members.read`, `events.read`
2. Generated an OAuth2 Access Token using Postman.
3. Implemented a simple Java program to call `/team/members/list`.

## Run Locally
### Prerequisites
- Java 11+
- Maven
- Git

### Setup
```bash
git clone https://github.com/<your-username>/dropbox-java-demo.git
cd dropbox-java-demo
mvn compile exec:java -Dexec.mainClass="com.cloudeagle.DropboxTeamMembersListHttp"
