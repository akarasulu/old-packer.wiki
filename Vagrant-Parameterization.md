User Requests
=============

From user feedback, we've realized the current vagrant configuration is not flexible enough to meet all needs. Although we do not have much non-developer (project outsider, user community) feedback, I'm sure we're going to hear similar arguments from them too.

Developers
----------

Devs are asking for a flexible vagrant configuration to meet their different needs. Some want to launch a 'dev', 'stage', or 'prod' peer. Some want to install an experimental snap from their own branch rather than through the environment channels on the Ubuntu store. Some want the VM to be bridged and some don't. Some need many peers and resource hosts to experiment or test various scenarios.

Many devs and even users will need to have multiple vagrant VM's running on the same physical machine so we have to support that. Most will be using VirtualBox, and I myself cannot live without a libvirt version.

Techniques
==========

Vagrant has multiple levels of customization, **BUT**, we need to be careful to avoid sapping our energy and time with more code etc. We need simple approaches and I'm a big fan of zero configuration and smart defaults.

Directory Layout - ABANDONED
----------------------------

I'm thinking of using directory structure to send cues to Vagrant on how to configure machines. Vagrant needs each Vagrantfile in its own directory anyway, so if using one machine with multiple Vagrant launches it makes sense to organize them in a hierarchy and use the paths to insinuate configuration:

```
subutai
  ./dev
  ./[stage|master]
     ./peers[_${iface}]
        ./${name}
     ./rhosts[_${iface}]
        ./${name}
     ./nobridge
        ./${network}
  ./prod
  ./other
```

**NOTE**: I used the stage/master environment to expand out folders, but the same structure exists in all environment directories. Both these words are going to be treated as synonyms for the same environment just in case someone makes a mistake confusing them.

### Rules

* All directory path component names are lowercase, and underscores are used as '_' term separators.
* If the root of the hierarchy, the `subutai` directory, is missing then no configuration inferences are made using the directory structure. We fall back to preset defaults.
* The second directory layer is the staging environment used which drives the snap used. If other, then a local snap needs to be specified. How do you specify the snap to use? TBD.
* The third directory layer differentiates:
  * peers: a single bridged VM with management provisioned to be a peer
  * rhosts: a single bridged VM with just the snap provisioned to be a RH
  * nobridge: a single or multi-VM configuration on a private NAT'd network
* The final and fourth layer separates the VMs by name or NAT'd environments by their private networks

### Variables

Variables are embedded into the directory names using this scheme:

* iface - [OPTIONAL] bridge interface otherwise vagrant will prompt at the command line for it
* name - [MANDATORY] virtual machine name, and if a peer, should be the name used to register it in future
* network - [MANDATORY] private NAT network name or class A network IP with 255.255.255.0 mask presumed

### Explanations






