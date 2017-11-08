This was a question originally posed by https://github.com/lbthomsen on the Subutai Slack channel regarding our vagrant boxes:

> vagrant ssh
> sudo /snap/bin/subutai import management
>
> Is there a reason why that is not bundled in the original virtualbox image already?

The question is very valid. In fact, the question can extend to the Subutai Snap as well which is installed during the VM provisioning phase. When you vagrant up the machine is downloaded (if not cached) and then instantiated. Following instantiation of the VM the Subutai Snap is installed automatically during the provisioning phase. So why did we leave the installation of the Subutai Snap and the Management Container as post instantiation steps? I will break this down into a couple more specific questions:

## Why install the Subutai Snap during the provisioning step?

Relative to the OS image, the Subutai Snap changes much more frequently. If we installed the Subutai Snap into the box image, then we would need to release a new version of the entire box image with each Subutai Snap release. If we bundled the Subutai Snap with the OS image then the user will have to download the whole image with each release. By delaying snap installation to the provisioning phase, users can destroy and re-up or just use `vagrant provision` to re-provision the machine. 

## Why leave management container installation up to the user after provisioning?

The user might **NOT** want to build a peer: installing management turns a Resource Host (RH) into a Subutai Peer. The user might want to build a RH to add it to another already existing Peer. **NOTE** that successfully installing the Subutai Snap on any host turns it into a Resource Host. So we leave the import of the management container turning the RH into a peer up to the end user based on what they desire to use the VM for.
