### install project:
  `rvm use 2.1.1`
  `gem i rails` 
  `git init`
  `rails new pm -­d postgresql ­­--skip­bundle`
  `git init`


### connect heroku:
:TODO!



## Travis:
*create a file /.travis.yml*
----
language: ruby
rvm:
- 2.1.0
cache: -apt -bundler
env: -DB=postgresql
script:
- RAILS_ENV=test bundle exec rake db:migrate --trace
- bundle exec rake
before_script:
- cp config/database.yml.travis config/database.yml
- psql -c 'create database travis_YOURapp_test;' -U postgres


deploy:
  provider: heroku
  api_key:
    secure: %_api_key_%
  app:
    dev: dev-depositarium
    master: depositarium
----

Теперь Travis после успешного выполнения будет деплоить на heroku.
В зависимости от ветки: 
branch deb -> dev-depositarium.heroku.com
branch master -> depositarium.heroku.com

%_api_key_%

----
gem install travis 

  generate_key:
    travis encrypt $(heroku auth:token) --add deploy.api_key

  or:
    travis setup heroku
----



*config/database.yml.travis*
----
test:
  adapter: postgresql
  database: travis_depo_test
  username: postgres

----





