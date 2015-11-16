# Examples of Processes

Below are examples of processes that can be described in .yml file.

#### Test

    test:
      prepare:
         - bundle install --path /bundle
         - bin/rake db:create
      service: rails
      dependencies: [postgresql, redis]
      folder: /app
      cmd: bin/rspec
      env:
         - RAILS_ENV=test
         - RACK_ENV=test

#### Server

     server: &server
        except: master
        prepare:
          - bundler --version
          - bundle install --path /bundle
          - bin/rake db:create db:migrate db:seed
          - bin/rake assets:precompile
        service: rails
     dependencies: [postgresql, redis]
     folder: /app
     cmd: foreman start
     port: 80
     env:
       - RAILS_ENV=production
       - RACK_ENV=production
       - PORT=80
       - MAIL_ERRORS_TO=termsdev@cssum.net
       - ADMIN_USER=admin

#### Staging

    staging:
      prepare:
        - bundler --version
        - bundle install --path /bundle
        - bin/rake db:create db:migrate db:seed
        - bin/rake assets:precompile
      service: rails
      dependencies: [postgresql, redis]
      folder: /app
      cmd: foreman start
      ports:
        - 80
        - 3000
        - 3001
      env:
        - RAILS_ENV=production
        - RACK_ENV=production
        - PORT=80
        - MAIL_ERRORS_TO=termsdev@cssum.net
        - ADMIN_USER=admin
      except: []
      only: master
      dependencies: [cached_postgresql, cached_redis]
