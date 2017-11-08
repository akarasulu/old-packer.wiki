This is another great question from https://github.com/lbthomsen that we need to address in a FAQ for others to also benefit. Here's the question from the Subutai Slack channel:

> 2: Following install description on web-site: (edited)
>
> [10:45] VirtualBox by default can only use NAT interface.  The bridge version require quite substantial configuration changes.  If the bridge version is not necessary, then why bother with it in the first place.  Only creates mud/confusion.  Rename the subutai-nobridge to subutai and the subutai to subutai-bridge (or ditch it completely).

Again the choice of the bridged or NAT'd configuration depends on how the end user wants to use the VM. In the NAT'd case, a pain free yet limited peer configuration can be setup quickly to kick the tires in 5 minutes. The problems of being able to get an IP from the external DHCP server goes away. The setup is clean and isolated and should work for everyone in a trail configuration.

For anything serious this is not an ideal configuration because you cannot add more resource hosts to this peer. Subutai uses Simple Service Discovery Protocol (SSDP) which depends on broadcasts to discover new resource hosts on a subnet. This is the mechanism used to add new resource hosts to a peer and grow the resources it can share with others. With different NAT'd networks, two VM's cannot see each other and one cannot be added (at least easily) to the other. So for the trial case the NAT'd configuration is OK. For anything serious requiring more resources in the peer it is not.

```VirtualBox by default can only use NAT interface.```

This is a good point that should be addressed. Vagrant does not allow bridged networking. To make this work we use a hack: [see wiki page about hack](https://github.com/akarasulu/packer/wiki/%5BVirtualBox%5D-Making-vagrant-use-different-NAT-adapters). The hack is applied in the provisioning step to use multiple interfaces while allowing vagrant ssh and provisioning to continue.




[10:47] 
Since default virtualbox on debian does NOT have bridge, I would suggest the default install being that and the other one a -bridge version for experts.  Or perhaps more to the point - if there is no real benefit of the bridge version why bother?


[10:49] 
Oh and I can somewhat understand that during development some stuff is probably easier with the bridge version.  My above thoughts would be the end-user thoughts.