# Heroku
* checkout heroku buildspack to support containers
`heroku stack:set container -a vaadin-showcase`
* place heroku.yml configuration file to project root
* create Dockerfile with last CMD instruction that will be used by heroku to run container
* you must run application on port that heroku pass through $PORT environment variable
