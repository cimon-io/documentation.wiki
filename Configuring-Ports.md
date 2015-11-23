# Configuring Ports
<!-- TOC depth:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Configuring Ports](#configuring-ports)
	- [port/ports entry](#portports-entry)
	- [Creating subdomains](#creating-subdomains)
	- [Correlation between Ports and Build Outcomes](#correlation-between-ports-and-build-outcomes)
<!-- /TOC -->
## port/ports entry
In the **Processes** sections, there can be a **port** or **ports** entry. For example:

    server:
       port: 80
or

    server:
       ports:
        - 80
        - 443

This can be taken into account when referring to ports from the .yml file. You сan include both **port** and **ports** options in your code.

## Creating subdomains
Each port has its own subdomain. For example:

    61356ci.cimon.pub:80
The name of the subdomain is generated based on a process name and on on a unique ID of a pull request.
- If port is indicated for only one process within one pull request, the subdomain name is generated based on a unique ID of a pull request.
- If at least two processes have the **port** or **ports** entry, or there is more than one pull request, a separate subdomain is created for each process.

If there is no **port** or **ports** entry in the processes section, no subdomain is provided.

## Correlation between Ports and Build Outcomes

If there is a **port (ports)** entry in the **process** section in cimon.yml file, the build will pass of fail regardless of the process success or failure.

If there is no **port (ports)** entry in the **process** section, the build will pass if the process passes, and will fail if the process fails.
