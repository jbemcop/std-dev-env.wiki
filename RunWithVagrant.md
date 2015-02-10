# Running with Vagrant
Follow the instructions below for running the VM using Vagrant.

- [Built the VM](https://github.com/jbemcop/std-dev-env/wiki/Building)
- Change to `<SRC_ROOT>/vagrant` directory
- Add the Vagrant Base image to Vagrant by running:
  - `vagrant box add jbemcop-fedora20-base ../builds/vagrant/virtualbox/jbemcop_fedora-20_x86-64_virtualbox.box`
- Run `vagrant up` to Start the VM