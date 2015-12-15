# Dependencies

The location for dependencies to be available to the application. Listing them under dependencies entry in cimon.yml will download and compile them on your server. For example:

    test:
        dependencies: [postgresql, redis]
