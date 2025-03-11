## Create IDM Provisioning File

- After IDM LCM is installed, we can start the provisioning wizard to create a response file, in which it specifies all parameters for all IDM components to use.

```
su - oracle
JAVA_HOME=/oracle/jdk6
export JAVA_HOME
cd /oracle/idm/Oracle_IDMLCM1/provisioning/bin 
./idmProvisioningWizard.sh &
```
- In `Create Response File` screen, select `create a new identity management environment provisioning response file`

- In `Product List` screen, select everything in the product list (default)

- In `Install Location` screen, put the folder as below.  
  - The `Software Repository Location` field, this is the `<STAGE>` folder and it contains the `installers` folder

![image](https://github.com/user-attachments/assets/bf304099-0570-4cb2-9e43-61af09ae2e6d)

- In `Node Topology` screen, select `Single Server`, and put the FQDM of the `FAIDM` node

![image](https://github.com/user-attachments/assets/4c54c4ad-cefc-44e2-9e0c-c17c0dd6acec)

- In `Common Passward` screen, set `Welcome1` for IDM users

![image](https://github.com/user-attachments/assets/17bc3ed7-0b1f-4c11-a365-f29582573c43)

- In `IDM Configuration` screen, put the Realm DN as `dc=[hostname], dc=[domain], dc=[top-level domain]`

![image](https://github.com/user-attachments/assets/145742c5-dde0-4d4f-800b-abc8557480f9)

- In `OAM Configuration` screen, take the default settings

![image](https://github.com/user-attachments/assets/899c426b-1a14-40b3-8f05-1cda2e23cbbe)

- In `OID Configuration`, enter the database info. The SYS password is `Welcome1`

![image](https://github.com/user-attachments/assets/9d18e992-c53c-4e12-a0aa-a68d856b31bc)


