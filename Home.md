# Configuration overview

Cimon is a platform for building your applications and running staging servers.

.cimon.yml file describes the application settings and services needed for the build and test execution. It may consist of the following sections.

## Services
In this section you can list all services needed to build and test the application, and their Docker images. For example:

    services:
      postgresql:
         from: postgres
If the service data needs to be cashed in between builds, you can include such services in the same list, indicating the folder to be cashed under the **cache** entry.

    services:
       postgresql:
          from: postgres
       cashed_postgresql:
          from: postgres
          cashe:
            - /var/lib/postgresql/data
If you need to install additional tools to go with the service, you can list them under the **build** entry of the corresponding service. They will be executed before the start of the service just once, and cached for the future builds.

    services:
       rails:
          from: ruby:2.1.1
          cache:
           - /bundle
           - /app/public/assets
          build:
           - apt-get update
           - gem install bundler

## Processes

The following sections describe processes. The mandatory entries in the processes sections are the following:

  * **service**. Services from the **services** section, which are required to start the application, are listed.

  * **folder**. Location of the application source code.

  * **cmd**. The application starts from this location.

### Test

You can specify all tasks needed for tests to run properly, and install all dependencies needed to provide a consistent environment for the tests under the **prepare** entry. This entry is optional. For example.

    test:
       prepare:
         - bundle install --path /bundle

The location for dependencies to be available to the application can be indicated in the **dependencies** entry. This entry is optional.

**env**. Environmental variables.

### Server
**except**. Optional.

**prepare**. Optional. All tasks, databases, and dependencies, that need to be prepared for the server to work as expected.

**dependencies**. Optional. Location of dependencies.

**port**. Optional The address, which Cimon can make available online.

**env**. Environmental variables.

### Staging
This section includes the list of servers and dependencies, needed for the staging environment to work properly. For example.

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
