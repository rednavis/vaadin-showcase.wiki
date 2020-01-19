# Heroku
* checkout heroku buildspack to support containers:
`heroku stack:set container -a vaadin-showcase`
* create _heroku.yml_ configuration file in project root
* create _Dockerfile_ with last _CMD_ instruction that will be used by heroku to run container
* you must run application on port that heroku pass through _$PORT_ environment variable
