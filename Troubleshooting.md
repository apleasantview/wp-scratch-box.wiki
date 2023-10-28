### [Win 11] Vagrant timeout/stuck on `wp-scratch-box: SSH auth method: private key`
Destroy the box with `vagrant destroy -f`. Open the VirtualBox Manager GUI and go to "File > Tools > Network Manager". Remove the "VirtualBox Host-Only Etherent Adapter #{$number}" wit IPv4 Prefix 172.16.0.1/24. Run `vagrant up` again. [[ref](https://github.com/hashicorp/vagrant/issues/11987#issuecomment-903666254)]

**Note:** Having the VirtualBox Manager window open seems to inexplicably help with this issue too... 🤔