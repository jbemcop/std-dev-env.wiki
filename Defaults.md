# VM Defaults
The following page contains the default information for the VM that is created.

## User Accounts

|User|Pass|
|---|---|
|root|vagrant|
|vagrant|vagrant|
|jbemuser|jbempass|

Note: The `jbemuser` account will not be created if you modified the `vm_user` property in the `config.properties` file.

## Configured Maven Repositories
The following Maven repositories are automatically configured in your maven settings.xml file when the VM is built.

 - https://repository.jboss.org/nexus/content/groups/public/
 - https://repository.jboss.org/nexus/content/groups/public/
 - https://maven.repository.redhat.com/techpreview/all/
 - https://maven.repository.redhat.com/earlyaccess/all/

## Offline Maven Repositories
Any offline Maven Repositories that were added during the build of the VM will have been copied and extracted into the directory `/opt/maven/repo'.

## Product Installers
Any product installers that were added during the build of the VM will have been copied into the directory `/home/jbemuser/installers`. If you have changed the default user from `jbemuser` then the files will have been placed into the appropriate home directory.