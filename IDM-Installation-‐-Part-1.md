- After setting up the database schemas for IDM, we can then create the IDM application.  But First, we need prepare the provisioning program, then setting all parameters, and finally running the actual provisioning.

> [!IMPORTANT]
> Create a root folder called `oracle`, and give its ownership to user `oracle`.  Then put JDK6 under this folder. All IDM software components are installed under this folder.   
```
(as root)
mkdir /oracle
chown oracle:oracle /oracle
su - oracle
unzip <stage>/installers/jdk/jdk6 /oraclee
```

### Install IDM Provisioning Wizard
- The provisioning is donw Identity Management Lifecycle Management (IDM LCM)

```
su - oracle
cd <stage>/installers/idmlcm/idmlcm/Disk1/
./runInstaller -jreLoc /oracle/jdk6 &
```

- You will be prompted to create Oracle Inventory, just follow the instructions. The Wizard will restart again.

- 



