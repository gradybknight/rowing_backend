# Project Description

This is the backend for a full stack application for rowing training. I am also using this as a way for me to learn Rust and it's ecosystem. I'll eventually have a frontend which but that is out of scope. However, we will need to do authentication and authorization. I'd like to use JWT based authentication.

## thoughts

- I'd like to use a docker-compose file to set up a postgres database for local development.
- production deployment will be on a k8s cluster using a remote postgres database (some clound hosted TBD service).
- I don't know the rust ecosystem - are there frameworks for building backend applications? If so, what ones should I choose

## Use of backend

- Users will upload a training data file which is either a csv or json of structured data. Eventually we'll want to build a parser for each data file type which verifies the file is of an expected structure. I assume we'll use `serde` for this. For now, let's build the following endpoints
  - POST /upload/nk which recieves a csv file
  - POST /upload/rp which recieves a json file
  - I'll provide example data in a later story

## Current work

For now, let's build the following:

- we'll build out future stories after initial scaffolding of the application which define additional endpoints
- build the docker-compose file. If I were developing in node, I'd keep the node application out of the docker-compose, only starting supporting services (e.g. database). Is this the same for Rust?
- build a README.md file including instructions for starting the docker-compose file.
- Identify and install rust backend frameworks as apporpriate
- Identify and install rust supporting packages as apporpriate
- build a `/health` endpoint which shows both application and database health
- I have `colima` and `docker` installed on my local machine.
