- The virtual machine `FAIDM` have 2 hard drives, one for the CentOS, and one is for staging files.
- After this OS is ready, transfer the FA media files downloaded from eDelivery to a temp folder in the OS drive 
- format and mount the other hard drive 
- Create a folder called `STAGE` and unzip all the files to this mount point:

```
mkdir mnt/STAGE
mount /dev/sdb1 /mnt/STAGE
cd /tmp/archives
unzip -q -o V74516-01.zip -d /mnt/STAGE
unzip -q -o V74517-01.zip -d /mnt/STAGE
unzip -q -o V74518-01.zip -d /mnt/STAGE
unzip -q -o V74519-01.zip -d /mnt/STAGE
unzip -q -o V74520-01.zip -d /mnt/STAGE
unzip -q -o V74521-01.zip -d /mnt/STAGE
unzip -q -o V74522-01.zip -d /mnt/STAGE
unzip -q -o V74523-01.zip -d /mnt/STAGE
unzip -q -o V74524-01.zip -d /mnt/STAGE
unzip -q -o V74525-01.zip -d /mnt/STAGE
unzip -q -o V74526-01.zip -d /mnt/STAGE
unzip -q -o V74527-01.zip -d /mnt/STAGE
unzip -q -o V74528-01.zip -d /mnt/STAGE
unzip -q -o V74530-01.zip -d /mnt/STAGE
unzip -q -o V74531-01.zip -d /mnt/STAGE
unzip -q -o V74532-01.zip -d /mnt/STAGE
unzip -q -o V74533-01.zip -d /mnt/STAGE
```

- Then you should see a new folder `/mnt/STAGE/installers/`, and all FA files are under it.  This folder will be represented as `<STAGE>` in the rest of the document.