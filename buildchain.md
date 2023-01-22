# js webpack babel ts react node npm build chains

Every few years you need to update all your packages and modify how you build projects. Past working build environments include `spa`, `spa1`, `hooks`, `hooks2`, and partially working build environments include `hooks3' `v17` and `v18`. Most articles create one build environment with its own node_modules for each project. I prefer creating multiple projects on top of one master package.json and node_modules shared by all projects. 

## useful tools and subtasks
* `npm npm-update`: to update package.json to all the latest package release versions
* [npm depcheck](https://www.npmjs.com/package/depcheck) for analyzing the dependencies in a project

## refs 1/22/23
https://javascript.plainenglish.io/learn-5-optimization-tips-for-webpack-step-by-step-cc81eb41a1c7 