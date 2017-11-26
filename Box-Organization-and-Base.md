We need to simplify the boxes we have for users and for development.

Background
----------

The filesystem layout is consistent across all bridged and non-bridged configurations.

**QUESTION**: Do we need to go through the installation process to handle bridged and non-bridged configurations? 

> Bridged configurations use the Vagrant hack and creates multiple interfaces with the first interface being the bridged interface. Subutai expects this, while Vagrant wants the first interface to be NAT'd (or hostonly for VirtualBox) for vagrant ssh to work. The base Vagrant box's Vagrantfile needs to be specifically tailored to the hypervisor to make the hack work. It's possible yet more complicated to apply these hacks to convert a nobridge configuration into a bridged one after OS installation.

Additionally ...

> The preseed file in bridged configurations has to automatically select the bridged interface as the default gateway during the installation. Hence preseed files will be different. This can be managed post installation by altering another base box by configuring networking.

Base Box
--------

The default should always be `nobridge` since it is the safest configuration. It will always work in every case. And it might make sense to fall back to using Ubuntu Server 16.04.3 LTS instead of sticking to my favorite and lighter Debian.

Hence there's no need to have a box called based to build both the `bridged` and `nobridge` boxes. The base box is effectively the `nobridge`.

Bridged Box
-----------

The `bridged` box should be called just that so users can pick:

```
vagrant init subutai/bridged
```

or ...

```
vagrant init subutai/nobridge 
```

Packer can pull down the already installed, and partitioned Ubuntu based `nobridge` base box and build out the network interfaces to create a bridged box using the hack. 