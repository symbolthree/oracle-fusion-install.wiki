After setting up the database schemas for IDM, we can then create the IDM application.  But First, we need the installation program.

- In the `FAIDM` node, we are supposed to have the FA installation media archives extracted to a folder, and it is refered as `<stage>` folder.  



### Install IDM Provisioning Wizard

```
su - oracle
cd <stage>/installers/idmlcm/idmlcm/Disk1/
./runInstaller -jreLoc /oracle/jdk6 &
```

- You will be prompted to create Oracle Inventory, just follow the instructions. The Wizard will restart again.

- 



