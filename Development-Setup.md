# ConU Course Planner Development Setup

Welcome to ConU Course Planner. Below is a guide to getting set up with our development process so that you can start contributing to our project 😄.

## A bit on our tech setup

NOTE: This is only background information - if you only want to be able to deploy the project then skip to the next section [Installing the dependencies and deploying the project](#installing-the-dependencies-and-deploying-the-project)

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

#### 2. Our MongoDB database server

- Started via `sudo mongod --dbpath=/opt/cp-course-db &` 
- View contents of db via `mongo` (this command starts the [mongo shell](https://docs.mongodb.com/getting-started/shell/client/))

The backend of our website (the REST API) communicates with this server in order to perform the aforementioned functions.

We have two databases `courseplannerdb` (used only by prod version of website) and `courseplannerdb-dev` (shared by all development versions of website). Each database contains documents of two important data types related to the functioning of the website: 

[`courseInfo`](/stumash/CoursePlanner/blob/master/webscraping/courseInfo/storing/courseInfoSchema.json) which represents information related to individual courses such as name, credits, pre-requisites, etc. 

[`courseSequences`](/stumash/CoursePlanner/blob/master/webscraping/courseSequences/storing/courseSequenceSchema.json) which represents the sequence of courses recommended to students by Concordia that they should take from their first to last semester. 

#### 3. Our webscraper cron job

- Crontab entry: `0 0 * * * sh /opt/cp-webscraping/scrapeTheWeb.sh --prod` 

This is a [cron job](https://en.wikipedia.org/wiki/Cron) which periodically (currently every 24 hours) runs a shell script which performs all of our data acquisition (scraping) by downloading various public concordia webpages, pulling and formatting relevant data out of the pages, then storing the results in the `MongoDB database`. The fact that it runs periodically ensures that changes to the concordia site will be continuously integrated into our database.

## Installing the dependencies and deploying the project

### Installation of dependencies

Before you can build & deploy the project, you must fulfill the following requirements:

#### 1. Install [nodejs](https://nodejs.org/en/)

Once node is installed on your computer, navigate to the root directory of the project and run the command `npm install`. This will make sure that all the node-specific dependencies for our project are downloaded onto your computer. The dependencies will be placed in a folder called `node_modules`.

Note that in this case node is not being used as a server, but instead as a sort of compiler via [babel](https://babeljs.io/) and [browserify](http://browserify.org/).

This is needed for step 1 of `deploy.sh`'s operations below.

#### 2. Install [maven](https://maven.apache.org/)

This is used as a java package manager as well as a compiler/build tool.

This is needed for step 2 of `deploy.sh`'s operations below.

#### 3. Get yourself authorized with the server

Username/Password signon is disabled for our server for security, so you will need to authenticate via private key. Github provides a [great guide](https://help.github.com/enterprise/2.10/user/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) on how to generate such a key. Once you have your key generated (it will probably located at `~/.ssh/id_rsa`), send the private key (not .pub) to Stu, Peter or David so one of them can add you to our list of allowed users. To verify that you have access, try to ssh into the server: `ssh david@conucourseplanner.online`.

This is needed for step 3 of `deploy.sh`'s operations below.

#### 4. Request a personal URL to deploy to

Simply ask Stu, Peter, or David to create you a personal url to deploy to. 

OR

If you've completed step 3 already then you can do this yourself as long as you know the password for `david` on the server (needed to use `sudo`). Simply use the first letter of your name to form the name of your folder: `courseplanner{firstLetter}`. The following are already taken: `courseplannerd`, `courseplanners`, `courseplannerp`, `courseplannerj`, `courseplannerm`. Then run the following command: `sudo cp -p ROOT.war couresplanner{firstLetter}.war`. Give Tomcat about a minute to load the new site, then visit your unique testing URL: `conucourseplanner.online/courseplanner{firstLetter}`

This is needed for step 3 of `deploy.sh`'s operations below.

### Deployment

Our project deployment process involves running our deploy script `deploy.sh`.

This shell script requires 1 command line option in order to execute. This option defines how the project will be built (either `development` mode or `production` mode) as well as its final destination (this affects the URL you will type into the browser to view the site).

You can also add the optional `--verbose` command if you wish to see the output of all the programs that the script executes.

#### How to use:

- To deploy to production: `sh deploy.sh prod` - Then visit `conucourseplanner.online` to view the site.
- To deploy to your personal URL: `sh deploy.sh yourName` - then take the first letter of yourName and visit `conucourseplanner.online/courseplanner{firstLetter}` to view the site. For example, `sh deploy.sh david` would result in the url `conucourseplanner.online/couresplannerd`

#### Underneath the hood, `deploy.sh` performs three operations:

1. Build/compile the frontend React code.
2. Build/compile the backend Java EE code and package it all together with the frontend assets (html, css, js) into a final build file: `courseplanner.war` - .war is similar to .zip so you can inspect it with winrar or an equivalent program
3. Deploy the .war file to our remote server via `scp`.

### Webscraping

You can run the webscrapers via `sh scrapeTheWeb.sh` with or without the `--prod` option. You can also run the individual scrapers and storers if you wish, just check out the contents of `scrapeTheWeb.sh`.

You can sync up the webscraper which runs in the cron job with whatever you have locally by running `deployScraper.sh`. 