# Milestone Report
Github Repo: https://github.com/ynsmrkrkmz/SWE573-ynsmrkrkmz

## Instructions
### For backend
go to infoshare-backend directory, and run following at command line to build:

`mvn compile`

to package the code up in JAR file, run:

`mvn package`

To execute the JAR file run:

`java -jar target/infoshare-0.0.1-SNAPSHOT.jar`

### For frontend
go to infoshare-frontend directory, and run following at command line to build:

`npm build`

to run on your local machine, install `node_modules` by running:

`npm install`

to run:

`npm start`

## What is done(related to Requirements and infrastructure)?
### Functionalities
1. **Register:**Users can register by using register page.
1. **Login:**User can login the credential they provide.
1. **Create community(Backend only):**Users can create communities by providing necessary information.
1. **Community details(Backend only):**User can get community details.
### Requirements
1. The system shall allow a community to have its unique name
1. The system shall provide three types of roles, Community Member, Community Owner and Moderator.
1. When a user creates a community, the user shall be the community owner
1. The system shall provide private communities
1. The system shall provide public communities
1. The community owner shall create a community guideline

## Infrastructure
![infra](https://github.com/ynsmrkrkmz/SWE573-ynsmrkrkmz/assets/47673647/7898073c-980c-4fc9-b8d4-be4370682d2b)

## Implementation
I use two main tools: ReactJS for the front end and Spring Boot for the back end. With Spring Boot, I set up the server, handle requests from the user, and interact with the database. I use ReactJS to create the user interface, manage how the app looks and behaves, and handle user interactions. Both parts need to work together smoothly. When users do something on the website, ReactJS talks to Spring Boot to get or change data. To ease managing API calls in ReactJS, I implement react-query library. I can handle request states easily. When a request is called, isLoading, data, isSuccess, isError and more states can be handled. In backend, I have controller, service, repository and entity layers. By using Java Persistence API (JPA), entities are migrated to database and repository layer can operate CRUD (Create, Read, Update, Delete) methods with JPA's repository interfaces. 

## Management Decision
My strategy in coding is always doing my best. Java and Spring Boot were a new challenge for me. Working with them takes more time than I think. Sometimes, I think changing my mind but I know that things taking more time in the beginning will help me more in further improvements. To tolerate this time and deliver project in time, I will work on the project im my free times. Thus, I want the project like how it has to be.