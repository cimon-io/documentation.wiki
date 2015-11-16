# Configuring Ports

In the **Processes** sections, there can be a **port** or **ports** entry. For example:

    server:
       port: 80
or

    server:
       ports:
        - 80
        - 443

This can be taken into account when referring to ports from the .yml file.

    ports = config{ports}||
      [config{port}]||
      [ ]

Each port has its own subdomain. For example:

    61356ci.cimon.pub:80
- If port is indicated for only one process, the subdomain address is generated based on a unique ID of a pull request.
- If at least two processes have the **port** or **ports** entry, a separate subdomain is created for each process. Also, you can create a custom subdomain name.
