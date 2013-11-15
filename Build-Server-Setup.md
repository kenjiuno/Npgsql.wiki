This page describes the steps used to set up the Npgsql build server.

## Give agent service start/stop permissions

When upgrading TeamCity, the agent needs to be able to stop and start the Windows service. This is how you can grant a normal user specific permissions on specific services:

 * Download and install subinacl from http://www.microsoft.com/en-us/download/details.aspx?id=23510
 * cd C:\Program Files (x86)\Windows Resource Kits\Tools\
 * subinacl /service \\nausicaa\TCBuildAgent /grant=teamcity_agent=TO

## Update build status back in github

* Download the plugin from https://github.com/jonnyzzz/TeamCity.GitHub, get the ZIP
* Drop the ZIP in the TeamCity content dir's plugins subdir
* Add the Build Feature "Report change status to GitHub". Configure everything appropriately, and be sure the user you set up has push access to the repository!