# Frequently Asked Questions

## Why does Download Progress stay at 0% when running Packer?
When downloading the Fedora 20 ISO, the download progress may stay at 0%. This is not a problem with the scripts or Packer, but a problem with the Fedora Server not returning a proper file size for the ISO. This can safely be ignored as the image will still be downloaded.

## Do I have to download that ISO every-time I run Packer?
No. Packer will cache the ISO and re-use it the next time you run it.

## I just want to restart the VM, do I need to run Packer?
No. If you just want to wipe away your current VM and start over, you do not need to rebuild the VM with Packer. Simply run `vagrant destroy` from `<SRC_ROOT>/vagrant` if you are using Vagrant and it will wipe away your current VM. Running `vagrant up` will create a new VM with the default state. If you are using Virtual Box you simply need to delete the VM you imported and re-import the base machine.