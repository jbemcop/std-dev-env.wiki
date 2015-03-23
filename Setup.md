# Setting up the VM
To Configure the VM to meet your needs you need to modify the contents of the `<SRC_ROOT>/setup` directory.

## Set VM Build Properties
There are several properties that can be changed to configure the VM to suit your needs. The following table lists the properties in the `config.properties` file that can be changed.

|Property|Default|Note|
|---|---|---|
|vm_user|jbemuser|The default user created for the Developer|
|vm_pass|jbempass|The default password for the `vm_user` property|

## Add Offline Maven Repositories
When building the VM you may have additional offline Maven repositories added. To do so, place the .zip file for any offline Maven repository you want added into the `<SRC_ROOT>/setup/filesToCopy/mavenRepos` directory.

## Add Product Installers
When building the VM you may add any product installers that you might need to your User directory. To do so, place the file for any installer you want added into the `<SRC_ROOT>/setup/filesToCopy/productInstallers` directory.