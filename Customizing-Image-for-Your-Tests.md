# Customizing Image for Your Tests

To prepare the build, based on your cimon.yml file, Cimon does the following:

1. The repository is cloned.

2. cimon.yml file is used to create the image for your build:
 - It initializes all services listed in the **services** section.
 - If a service has **build** entry, all the commands listed there are executed.
