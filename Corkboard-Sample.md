## Introduction

Welcome to the corkboard-sample wiki!

This repository is the home of the sample front-end for the ACS Technologies Corkboard project.  This code consumes our marketplace microservice API, [Corkboard](https://github.com/acstech/corkboard).

Our front-end utilizes the awesome Vue.js framework to showcase our API's different features.  To learn more about the wonders of Vue.js, check out their [documentation](https://vuejs.org/v2/guide/).

## Initial Build Setup

The front-end uses the webpack scaffolding for bundling project files.  The following commands will get the application ready for both development and production environments.

*NOTE*: This will only prepare the front-end. Check our API docs for its setup process. Once you have both the back-end and front-end setup completed, you should be almost good to go!

``` bash
# install dependencies
npm install

# serve with hot reload at localhost:8081
npm run dev

# build for production with minification
npm run build

# build for production and view the bundle analyzer report
npm run build --report
```