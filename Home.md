# How this box was built

* ``vagrant up`` with [hgb-phpdev-base](https://github.com/Digital-Media/hgb-phpdev-base/tree/v0.9.1)
* connect via ``vagrant ssh``
* In ssh-Terminal: ``sudo dpkg-reconfigure keyboard-configuration``
* Follow the instructions to switch keyboard layout to german
* ``exit``
* In Powershell: ``vagrant package --output hgb-phpdev-base.box``
* Upload the box to [packagist.org](https://app.vagrantup.com/fhooe/boxes/hgb-phpdev)
