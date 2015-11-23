# Configuring Your Builds and Tests

.cimon.yml file describes the application settings, and services needed for the build and test execution. It may consist of the following sections.

## Services
In this section you can list all services needed to build and test the application, and their Docker images. For example:

    services:
      postgresql:
         from: postgres
** Cimon supports all kinds of services available for Linux.**

### cache

If the service data needs to be cashed in between builds, you can include such services in the same list, indicating the folder to be cashed under the **cache** entry.

This folder path goes to the project root.

    services:
       postgresql:
          from: postgres
       cashed_postgresql:
          from: postgres
          cashe:
            - /var/lib/postgresql/data

Services for each process are cached in a separate folder.

### build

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

__Please note, that with Cimon you can use any kind of services available for Linux.__

## Processes

The following sections identifies [required](Optional-Settings-of-Processes) and [optional](Optional-Settings-of-Processes) processes.
