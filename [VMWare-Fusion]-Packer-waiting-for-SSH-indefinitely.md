Sometimes VMWare's DHCP configuration gets borked especially when you change, VM names, hostnames, and preseed file configurations. If you notice that you're waiting for SSH indefinitely. Just flush out your dhcp leases for vmnet8 (the NAT network) by truncating the file:

> /var/db/vmware/vmnet-dhcp-vmnet8.leases

Destroy all virtual machines and restart network services on VMWare Fusion.

> sudo /Applications/VMware\ Fusion.app/Contents/Library/vmnet-cli --stop
> sudo /Applications/VMware\ Fusion.app/Contents/Library/vmnet-cli --start
