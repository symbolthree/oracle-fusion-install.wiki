## Install Fusion Applications Provisioning Framework 

- Now you are in `FUSION` node.  Similar to IDM provisioning, you need to install the provisioning program, generate a response file, and finally run the provisioning.  

```
unzip <STAGE>/installers/jdk/jdk.zip /oracle
JAVA_HOME=/oracle/jdk6
export JAVA_HOME
cd <STAGE>/installers/faprov/Disk1/
./runInstaller -jreLoc /oracle/jdk6 &
```

- Similar to IDM LCM, you will be asked to configure the Oracle Inventory directory.  Follow the instructions, and the installer will restart.

- Prequisite Checks

![image](https://github.com/user-attachments/assets/063a45b9-4dac-450c-9a77-8a71b28a6284)

- Installation Location

![image](https://github.com/user-attachments/assets/a6476d5d-7fb7-49ae-8294-c518b492c65e)

- Finish the installation and 