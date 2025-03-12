## Install Fusion Applications Provisioning Framework 

- Now you are in `FUSION` node.  Similar to IDM provisioning, you need to install the provisioning program, generate a response file, and finally run the provisioning.  

- Same as in `FAIDM`, create OS group and user `oracle`, root folder `/oracle`, and then grant permission `chown oracle:oracle /oracle`. Prepare the JDK and run the installer:

```
su - oracle
unzip <STAGE>/installers/jdk/jdk.zip /oracle
JAVA_HOME=/oracle/jdk6
export JAVA_HOME
cd <STAGE>/installers/faprov/Disk1/
./runInstaller -jreLoc /oracle/jdk6 &
```

- Similar to IDM LCM, you will be asked to configure the Oracle Inventory directory.  Follow the instructions, and the installer will restart.

- In the Prequisite Checks screen, the RPM libraries checked are the same list as of `IDM Provisioning Wizard`.

![image](https://github.com/user-attachments/assets/063a45b9-4dac-450c-9a77-8a71b28a6284)

- Set Installation Location to `/oracle/prov`

![image](https://github.com/user-attachments/assets/a6476d5d-7fb7-49ae-8294-c518b492c65e)

- Finish the installation and a new folder `/oracle/prov` is created.

- Now you can start the Provisioning wizard to create the response file:

```
cd /oracle/prov/provisioning/bin
./provisioningWizard.sh -ignoreSysPrereqs true &
```

![image](https://github.com/user-attachments/assets/d8fff9c6-e856-413a-b99e-1684a20e9b29)

- In `Provisioning Configuration`, select `Oracle Fusion Accounting Hub`. The is the configuration with the smallest footprint, yet it has most of the basic Finance configuration. 

![image](https://github.com/user-attachments/assets/bc57d476-d474-4d8d-878c-e19f0c1d6306)

![image](https://github.com/user-attachments/assets/d460950f-9d8e-4534-bb02-f1111e115c98)

- In the `Installation Location` screen, all the passwords are `Welcome1`.  We install all the components under `/oracle/fusion`.

![image](https://github.com/user-attachments/assets/e280d811-7041-45fa-bb9b-80c4a130d392)

- Database Configuration is the info for `FADB` instance

![image](https://github.com/user-attachments/assets/db8a269e-fb2e-4aa8-8f9a-71ac831c8f25)

- Schema Passwords & ODI Password, `Welcome1` all the way !

![image](https://github.com/user-attachments/assets/c03601d7-cc8e-47aa-97ea-9f818887ecd1)

- In Basic Topology screen, select `One host for all domains`, and enter the FQDM of this node.

![image](https://github.com/user-attachments/assets/8b242044-bd6f-4e17-86cf-a620bbeba578)

- In Web Tier Configuration screen, again the hostname is FQDM of this node.

![image](https://github.com/user-attachments/assets/4633b8bc-9e8c-4129-9e15-5ec382da5d08)

- In Load Balancing screen, uncheck `Enable Load Balancing`.

- In the IDM Properties File screen, select the idmsetup.properties file created by IDM provisioning.  The content will be loaded and populated in the next few screens.

![image](https://github.com/user-attachments/assets/e267f762-618c-48da-958b-d6be1911b73f)

- In `Identity Configuration` and `Access and OPSS Configuration` screens, re-enter all the passwords.

![image](https://github.com/user-attachments/assets/f8604892-64fc-4705-8203-0e5e8fddd53c)

![image](https://github.com/user-attachments/assets/19351d31-a958-49c0-b7eb-dd0f2622eaa8)

- In IDM Database Configuration screen, enter the FADB info, and change the schema owner to `FA_MDS`.

![image](https://github.com/user-attachments/assets/3e847d9b-608b-49ad-b4b4-18fe2e138c11)

- Finish the wizard and the provisioning response files are generated in 
```
/oracle/prov/provisioning/bin/provisioning.rsp
/oracle/prov/provisioning/bin/provisioning_data/cwallet.sso

```
