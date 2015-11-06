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

## Test
The mandatory entries in the processes sections are the following:

  * **service**. Services from the **services** section, which are required to start the application, are listed.

  * **folder**. Location of the application source code.

  * **cmd**.
