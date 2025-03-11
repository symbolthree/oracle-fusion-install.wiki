- After setting up the database schemas for IDM, we can then create the IDM application.  But First, we need to prepare the provisioning program, then setting all parameters, and finally running the actual provisioning.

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
- The provisioning program is called `Identity Management Lifecycle Management` (IDM LCM), and it is under folder `installers/idmlcm`.

```
cd <stage>/installers/idmlcm/idmlcm/Disk1/
./runInstaller -jreLoc /oracle/jdk6 &
```

- You will be prompted to create Oracle Inventory, just follow the instructions. The Wizard will restart again.

- In the pre-requisite check, it will ensure these packages are installed in the OS:
```
binutils-2.17.50.0.6
compat-libstdc++-33-3.2.3-x86_64
compat-libstdc++-33-3.2.3-i386
elfutils-libelf-0.125
elfutils-libelf-devel-0.125
gcc-4.1.1
gcc-c++-4.1.1
glibc-2.5-12-x86_64
glibc-2.5-12-i686
glibc-common-2.5
glibc-devel-2.5-x86_64
glibc-devel-2.5-12-i386
libaio-0.3.106-x86_64
libaio-0.3.106-i386
libaio-devel-0.3.106
libgcc-4.1.1-x86_64
libgcc-4.1.1-i386
libstdc++-4.1.1-x86_64
libstdc++-4.1.1-i386
libstdc++-devel-4.1.1
make-3.81
sysstat-7.0.0
```



