What if you have lots of data - that needs transferring, that is produced, that you would like saved to disk?

We have provisioned a 1.5TB NFS volume that is mounted on the MDCS (and the MatLab VMs). 

It is available on the VMs and the cluster in /opt/matlab_scratch (for your scripts/logs), you should be able to scp to the space.

You should also be able to mount this on your local host for data transfer to the MDCS as well. When requesting access to the MDCS, make sure to ask for details.

**IMPORTANT NOTE**

This drive is shared. If your data is sensitive, or you are worried about other people seeing it, you will need to copy to a local drive and delete from the scratch space yourself.

The scratch space is similar to the /tmp/ space in a linux filesystem - only the person that creates the file can remove, rename, or delete it, but everyone can read it. 