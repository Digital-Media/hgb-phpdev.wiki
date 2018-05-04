# How this box was built

* ``vagrant up`` with [hgb-phpdev-base](https://github.com/Digital-Media/hgb-phpdev-base/tree/v0.9.1)
* connect via ``vagrant ssh``
* In ssh-Terminal: ``sudo dpkg-reconfigure keyboard-configuration``
* Follow the instructions to switch keyboard layout to german
* ``exit``
* In Powershell: ``vagrant package --output hgb-phpdev-base.box``
* Upload the box to [packagist.org](https://app.vagrantup.com/fhooe/boxes/hgb-phpdev)

# Building a Virtual Box Image, not using Vagrant to start

* copy hgb-phpdev-base.box and Vagrantfile to a different directory
* Remove shared folders and provisioning from Vagrantfile
* Start ``vagrant up`` to extract the Virtual Box Files to Folder "VirtualBox VMs"


* Start Virtual Box GUI 
* Select hgb-phpdev-base_* Image and clone it to hgb-phpdev-standalone
* Remove all shared folders added by vagrant
* Take a snapshot
* Add content to a code-Folder in VitrualBox VMs/hgb-phpdev-standalone, that can be mapped bei Vagrantfile in hgb-phpdev
* Zip the files in VirtualBox VMs and upload it to FHOOE-Cloud
