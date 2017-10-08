NOTE: Below is background information/general docs on the topic of this project. If want to know how to be able to build & deploy the project then please read our [Deployment Guide](/stumash/CoursePlanner/wiki/Deployment-Guide)

### Our server

The server we use to host our website is rented from Digital Ocean. The operating system is CentOS 7 and its IP address is `138.197.6.26` but all you have to remember is our domain name: `conucourseplanner.online`. If you can remember the name but need to know the IP address, you can always run `nslookup conucourseplanner.online`. Unfortunately all devs currently sign onto the server as the same user: `david`. This quirk may change in the future.

We have three processes related to this project which are constantly running on the server:

#### 1. Our main Tomcat server

- Installed at `/opt/tomcat` 
- Started via `sudo systemctl start tomcat`

This serves the frontend to all clients as well as a REST API. Our REST API provides a number of functions callable by the client via AJAX requests in the front end. These functions include but are not limited to:

POST `validate` -  send a sequence to the server and it responds with an indication of whether the sequence is valid or 
not. If invalid, it provides the list of issues which caused validation to fail.

POST `courseinfo` - send a course code to the server (e.g. `COMP 248`, `COMP 249`) and it will respond with the info 
related to that course. (See courseInfo database below).

POST `export` - send a sequence to the server and it responds with downloadable URL which provides a file containing the sequence in question in a human readable format (either `PDF` or `Markdown`).

GET `allsequences` - request this function to the server (no params) and it responds with a list of all the recommended course sequences we support (See courseSequences database below).

We have some rudimentary logging done by our backend via `log4j`. Normal logs (done with `logger.info()` in the Java code) will be written to the file named `/opt/tomcat/logs/courseplanner.log` and system logs (done with `System.out.print()`, `System.err.print()`, `Exception.printStackTrace()`) are written to `/opt/tomcat/logs/catalina.out`.

*IMPORTANT*: We are currently (as of Oct 8th, 2017) running tomcat with memory profiling enabled. This was done by updating `/opt/tomcat/bin/setenv.sh`, adding the options `-agentpath:/opt/yourkit/YourKit-JavaProfiler-2017.02/bin/linux-x86-64/libyjpagent.so` and `-XX:+HeapDumpOnOutOfMemoryError` to the `CATALINA_OPTS` variable. This change can be reverted by replacing `setenv.sh` with the default one that comes with tomcat which I backed up in a file called `setenv.backup.sh`

#### 2. Our MongoDB database server

- Started via `sudo mongod --dbpath=/opt/cp-course-db &` 
- View contents of db via `mongo -u username -p password --authenticationDatabase=admin` (this command starts the [mongo shell](https://docs.mongodb.com/getting-started/shell/client/))

Two users are allowed to interact with the DB:

- User 1: username=username, password=password - this user has read-only access

- User 2: username=tranzoneAdmin password={secret} - this user has read+write access and admin rights (manage users)

The backend of our website (the REST API) communicates with this server in order to perform the aforementioned functions.

We have two databases `courseplannerdb` (used only by prod version of website) and `courseplannerdb-dev` (shared by all development versions of website). Each database contains two collections:

[`courseData`](/stumash/CoursePlanner/blob/master/webscraping/courseInfo/storing/courseInfoSchema.json) which represents information related to individual courses such as name, credits, pre-requisites, etc. 

[`courseSequences`](/stumash/CoursePlanner/blob/master/webscraping/courseSequences/storing/courseSequenceSchema.json) which represents the sequence of courses recommended to students by Concordia that they should take from their first to last semester. 

#### 3. Our webscraper cron job

- Crontab entry: `0 0 * * * sh /opt/cp-webscraping/scrapeTheWeb.sh "$(< ~/tranzoneAdminPass.txt)" --prod`

This is a [cron job](https://en.wikipedia.org/wiki/Cron) which periodically (currently every 24 hours) runs a shell script which performs all of our data acquisition (scraping) by downloading various public concordia webpages, pulling and formatting relevant data out of the pages, then storing the results in the `MongoDB database`. The fact that it runs periodically ensures that changes to the concordia site will be continuously integrated into our database.

### React frontend

We have built a frontend to our application using react/ES6, and we build/compile it with babel and browserify.