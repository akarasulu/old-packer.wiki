### The Problem

Vagrant, by default, creates and uses the first NAT adapter to map it's SSH port. This can be problematic especially when you want to use a bridged network adapter as the first network interface and the default gateway. 

### The Solution

To trick Vagrant into using a different 2nd, 3rd, or 4th NAT adapter instead of the first requires using another SSH port and set up a port forwarding rule on the other NAT adaptor using hypervisor-specific management commands. You also have to make sure to create your bridged network on the first adapter:

```
...
  config.ssh.port = "4567"
  config.vm.network "public_network", :type => 'dhcp', :adapter => 1
  config.vm.provider "virtualbox" do |vb|
    vb.customize ["modifyvm", :id, "--nic2", "nat"]
    vb.customize ["modifyvm", :id, "--natpf2", "ssh,tcp,127.0.0.1,4567,,22"]
    ...
  end
...
```

This will allow the vagrant ssh to work on port 4567 on adapter 2 while allowing the first adaptor to be bridged and serve as the default gateway.

TODO: Document how we make this work during box build and then in the vagrant up provisioning step.