# How to Build the VM
Follow the instructions below for building the VM.

 - Install the Required Software
    - [Packer v0.7.5 or Greater](https://packer.io/downloads.html)
      - Create a new directory, `/opt/packer` on your hdd
      - Extract the contents of the Packer zip to `/opt/packer`
      - Add `/opt/packer` to your PATH environment variable
    - [VirtualBox v4.3.20 or Greater](https://www.virtualbox.org/wiki/Downloads)
 - Modify the Configuration Properties in `<SRC_ROOT>/setup/config.properties` to meet your needs
 - Download JBDS 7.1.1.GA Installer and add to `<SRC_ROOT>/setup/fileToCopy/productInstallers`
 - Change to `<SRC_ROOT>/packer` directory
 - Run `packer build fedora-20-x86_64.json`
   - The Fedora ISO is upwards of 4gb in size and as a result may take awhile to download.
 - Packer will Launch a VirtualBox VM for the Installation. Do not Disturb it.

## Completed Builds
The completed builds will be located in the following locations

- Virtual Box VM for [Importing Directly to Virtual Box](https://github.com/jbemcop/std-dev-env/wiki/RunWithVirtBox)
  - <SRC_ROOT>/builds/jbemcop_fedora-20_x86-64.tar.gz
    - Note: This VM will need to be extracted before importing into Virtual Box
- Vagrant Box for [use with Vagrant](https://github.com/jbemcop/std-dev-env/wiki/RunWithVagrant)
  - <SRC_ROOT>/builds/vagrant/virtualbox/jbemcop_fedora-20_x86-64_virtualbox.box
    - Note: This Box can be used as a Base Box or directly as is.
